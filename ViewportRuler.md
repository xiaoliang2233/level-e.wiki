### ViewportRuler
这个服务的主要目的是, 当进行滚动, 屏幕改变方向已经浏览器被resize时, 重新计算当前视口在整个html页面的绝对位置


```typescript

// auditTime的默认时间
export const DEFAULT_RESIZE_TIME = 20;
@Injectable()
export class ViewportRuler implements OnDestroy {

  /** Cached document client rectangle. */
  private _documentRect?: ClientRect;

  /** Stream of viewport change events. */
  private _change: Observable<Event>;

  /** Subscriptions to streams that invalidate the cached viewport dimensions. */
  private _invalidateCacheSubscription = Subscription.EMPTY;

  constructor(platform: Platform, ngZone: NgZone, scrollDispatcher: ScrollDispatcher) {
    // 浏览器触发resize, orientationchange 以及滚动事件的时候, 执行_cacheViewportGeometry方法更新document rectangle
    this._change = platform.isBrowser ? ngZone.runOutsideAngular(() => {
      return merge<Event>(fromEvent(window, 'resize'), fromEvent(window, 'orientationchange'));
    }) : observableOf();
    this._invalidateCacheSubscription = merge(scrollDispatcher.scrolled(0), this.change())
      .subscribe(() => this._cacheViewportGeometry());
  }

  ngOnDestroy() {
    // 取消订阅
    this._invalidateCacheSubscription.unsubscribe();
  }

  getViewportRect(documentRect: ClientRect | undefined = this._documentRect): ClientRect {
    if (!documentRect) {
      this._cacheViewportGeometry();
      documentRect = this._documentRect;
    }
    // 视口的左上角坐标
    const scrollPosition = this.getViewportScrollPosition(documentRect);
    // 浏览器高度
    const height = window.innerHeight;
    // 浏览器宽度
    const width = window.innerWidth;
    // 返回的是视口在整个html页面的绝对位置!
    return {
      top: scrollPosition.top, 
      left: scrollPosition.left,
      bottom: scrollPosition.top + height, 
      right: scrollPosition.left + width,
      height,
      width,
    };
  }
  // 获取视口的左上角坐标
  getViewportScrollPosition(documentRect: ClientRect | undefined = this._documentRect) {
    // 不传参数默认是获取的document.documentBody的ClientRect
    if (!documentRect) {
      this._cacheViewportGeometry();
      documentRect = this._documentRect;
    }
    // 获取视口的顶部位置
    const top = -documentRect!.top || document.body.scrollTop || window.scrollY ||
                 document.documentElement.scrollTop || 0;
    // 获取视口的左侧位置
    const left = -documentRect!.left || document.body.scrollLeft || window.scrollX ||
                  document.documentElement.scrollLeft || 0;
    // 返回视口的左上角坐标
    return {top, left};
  }
```