## scrolling

scrolling定义了一般元素的滚动事件, 跟scroll strategy不同, 那个是专门为overlay准备的滚动策略. 一般用户自己要订阅滚动事件的时候, 使用scrolling类, scrolling目前有两个类.

第一个类`CdkScrollable`是一个指令, 里面有一个subject对象, OnInit时订阅指令的host元素的滚动事件, 通知subject. 但subject并不是像用户来订阅的. 因为不期望这么管理整个项目的滚动事件. CdkScrollable类有个注册函数和注销函数, 分别在OnInit和OnDestroy的时候调用. 把这个类本身交给我们要说的第二个类`ScrollDispatcher`来保存

第二个类`ScrollDispatcher`是一个全局的服务, 会保存所有的CdkScrollable实例对象, 本身也会订阅window.document的滚动事件. 内部有一个`_scrolled`的subject, 每个CdkScrollable在ScrollDispatcher进行注册的时候, 都会订阅CdkScrollable的subject. 所以在整个浏览器页面的任意一个被CdkScrollable装饰元素 和 window.document 进行滚动的时候, 都会向`_scroll`发布事件. 用户只需注入这个服务, 使用scrolled方法就能获得滚动事件的Observable. 


### Scrollable

```typescript

@Directive({
  selector: '[cdk-scrollable], [cdkScrollable]'
})
export class Scrollable implements OnInit, OnDestroy {
  // 被 scrollDispatcher 订阅
  private _elementScrolled: Subject<Event> = new Subject();
  
  private _scrollListener: Function | null;

  constructor(private _elementRef: ElementRef,
              private _scroll: ScrollDispatcher,
              private _ngZone: NgZone,
              private _renderer: Renderer2) {}

  ngOnInit() {
    this._scrollListener = this._ngZone.runOutsideAngular(() => {
      return this._renderer.listen(this.getElementRef().nativeElement, 'scroll', (event: Event) => {
        this._elementScrolled.next(event);
      });
    });
    // OnInit向scrollDispatcher注册自己
    this._scroll.register(this);
  }

  ngOnDestroy() {
    // OnDestroy向scrollDispatcher注销自己
    this._scroll.deregister(this);

    if (this._scrollListener) {
      this._scrollListener();
      this._scrollListener = null;
    }
  }

  elementScrolled(): Observable<any> {
    return this._elementScrolled.asObservable();
  }

  getElementRef(): ElementRef {
    return this._elementRef;
  }
}

```

### ScrollDispatcher

```typescript

// AduitTime的初始值 20ms
export const DEFAULT_SCROLL_TIME = 20;

/**
 * Service contained all registered Scrollable references and emits an event when any one of the
 * Scrollable references emit a scrolled event.
 * ScrollDispatcher保存着所有Scrollable, 任意一个Scrollable触发scrolled事件时, 自身也会触发一个事件
 */
@Injectable()
export class ScrollDispatcher {
  constructor(private _ngZone: NgZone, private _platform: Platform) { }

  // 任意一个Scrollable触发滚动事件时, 都会_scrolled.next();
  private _scrolled = new Subject<CdkScrollable|void>();

  // 注册的一个window.document的滚动事件, 如果当前_scrolledCount为0时, 会自动取消该事件
  _globalSubscription: Subscription | null = null;

  // 用户定义事件的个数
  private _scrolledCount = 0;

  // scroll event subscriptions. 
  // scrollableReferences的名字改成scrollContainers
  scrollContainers: Map<Scrollable, Subscription> = new Map();

  // 保存一个scrollable(触发条件: Scrollable被创建后的OnInit操作), 并订阅该scrollable的滚动事件
  // 原来这个next里没有scrollable这个参数, 现在加上了, 目前来看, 如果是window.document的世界, 广播的数据才是空的
  register(scrollable: Scrollable): void {
    const scrollSubscription = scrollable.elementScrolled().subscribe(() => this._scrolled.next(scrollable));
    this.scrollableReferences.set(scrollable, scrollSubscription);
  }
  
  // 删除一个scrollable(触发条件: Scrollable被销毁时的OnDestroy操作), 并取消订阅scrollable的滚动事件
  deregister(scrollable: Scrollable): void {
    const scrollableReference = this.scrollableReferences.get(scrollable);

    if (scrollableReference) {
      scrollableReference.unsubscribe();
      this.scrollableReferences.delete(scrollable);
    }
  }

  // 用户主要使用的方法, 可以另设置一个AuditTime, 返回一个Observable来提供订阅功能
  // 订阅时 主要操作是把observer传递个了_scrolled 就是'this._scrolled.subscribe(observer)'
  
  scrolled(auditTimeInMs: number = DEFAULT_SCROLL_TIME): Observable<void> {
    return this._platform.isBrowser ? Observable.create(observer => {
      if (!this._globalSubscription) {
        this._addGlobalListener();
      }

      // 根据AuditTime是不是0来决定用不用operator
      const subscription = auditTimeInMs > 0 ?
        auditTime.call(this._scrolled, auditTimeInMs).subscribe(observer) :
        this._scrolled.subscribe(observer);

      // 订阅人+1
      this._scrolledCount++;
      
      // 当人家的Subscription.unsubscribe的时候调用的下面的回调函数
      return () => {
        subscription.unsubscribe();
        // 取消关注!
        this._scrolledCount--;
        // 很棒的设计! 如果当期没有人订阅的时候, 会把_globalSubscription也给取消了, 节约资源~
        if (this._globalSubscription && !this.scrollableReferences.size && !this._scrolledCount) {
          this._globalSubscription.unsubscribe();
          this._globalSubscription = null;
        }
      };
    }) : observableOf<void>();
  }

  // 给定一个元素, 返回所有包含此元素的scrollable
  // 具体的使用在UI组件里, 配合着scroll strategy [todo] 再详细的解释下使用
  // 人家改了名字, 原来的名字是getScrollContainers
  getAncestorScrollContainers(elementRef: ElementRef): Scrollable[] {
    const scrollingContainers: Scrollable[] = [];

    this.scrollContainers.forEach((_subscription: Subscription, scrollable: Scrollable) => {
      if (this.scrollableContainsElement(scrollable, elementRef)) {
        scrollingContainers.push(scrollable);
      }
    });

    return scrollingContainers;
  }

  // 针对单个Scrollable, 观察scrollable是否包含给定的元素
  // 这个方法应该是私有的, 人家也改了
  private _scrollableContainsElement(scrollable: Scrollable, elementRef: ElementRef): boolean {
    let element = elementRef.nativeElement;
    let scrollableElement = scrollable.getElementRef().nativeElement;
    // 递归查找
    do {
      if (element == scrollableElement) { return true; }
    } while (element = element.parentElement);

    return false;
  }
  
  // 为window.document添加scroll事件的响应函数
  private _addGlobalListener() {
    this._globalSubscription = this._ngZone.runOutsideAngular(() => {
      return fromEvent(window.document, 'scroll').subscribe(() => this._scrolled.next());
    });
  }
}

```