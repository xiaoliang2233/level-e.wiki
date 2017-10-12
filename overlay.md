### overlay, overlayRef, 和 overlayContainer 都是什么?

template 和 templateRef 的区别是, 前者一个模板, 后者是一个类, 这个类算是一个工具, 可以操作这个模板
```typescript
class TemplateRef<C> {
  get elementRef: ElementRef
  createEmbeddedView(context: C): EmbeddedViewRef<C>
}
```
viewContainer 和 viewContainerRef , 前者是一个视图容器, 后者视图容器索引是一个工具类, 用了操作这个视图
```typescript
class ViewContainerRef {
  get element: ElementRef
  get injector: Injector
  get parentInjector: Injector
  clear(): void
  get(index: number): ViewRef|null
  get length: number
  createEmbeddedView<C>(templateRef: TemplateRef<C>, context?: C, index?: number): EmbeddedViewRef<C>
  createComponent<C>(componentFactory: ComponentFactory<C>, index?: number, injector?: Injector, projectableNodes?: any[][], ngModule?: NgModuleRef<any>): ComponentRef<C>
  insert(viewRef: ViewRef, index?: number): ViewRef
  move(viewRef: ViewRef, currentIndex: number): ViewRef
  indexOf(viewRef: ViewRef): number
  remove(index?: number): void
  detach(index?: number): ViewRef|null
}
```
由此, 来认识一下overlay和overlayRef, overlay应该就是一个面板, 这里面有我们动态加载的内容. overlayRef就是一个工具类, 用操作这个面板的.overlay 其实是一个 PortalHost, 然后通过overlayRef操作来展示或者移除到这个overlay之中的Portal. 问题是, 为何不直接用PortalHost(即overlay)直接操作呢? 我也不知道呢!!😁

overlayContainer是什么? overlay通过overlayRef来承载portal, 那么承载多个portal就需要多个overlay了, 所有的overlay都被限定在overlayContainer之中, 意思就是overlayContainer就是一个容纳overlay的容器;

### overlay
```typescript
// 为每一个overlay创建一个唯一的id
let nextUniqueId = 0;

// 创建一个默认的配置
let defaultConfig = new OverlayConfig();

// 创建Overlays的服务. Overlays是动态创建的(PortalHost这玩意儿竟然也是动态创建的), 

@Injectable()
export class Overlay {
  constructor(public scrollStrategies: ScrollStrategyOptions,
              private _overlayContainer: OverlayContainer,
              private _componentFactoryResolver: ComponentFactoryResolver,
              private _positionBuilder: OverlayPositionBuilder,
              private _appRef: ApplicationRef,
              private _injector: Injector,
              private _ngZone: NgZone) { }
  // 创建一个overlay, 返回overlayRef
  create(config: OverlayConfig = defaultConfig): OverlayRef {
    // 创建一个div, 并未这个div加上一个唯一的overlayId, 最后放在了overlayContainer里
    const pane = this._createPaneElement();
    // 新建一个DomPortalHost中把这个div给传了进去, 这个DIV就是一个HostElement, 任何在DomPortalHost里添加的portal都会被挂载到这个div之中
    const portalHost = this._createPortalHost(pane);
    // 把新建的DomPortalHost和HostElement都传给了OverlayRef, 并返回
    return new OverlayRef(portalHost, pane, config, this._ngZone);
  }
  // todo 解释这个
  position(): OverlayPositionBuilder {
    return this._positionBuilder;
  }

  private _createPaneElement(): HTMLElement {
    let pane = document.createElement('div');

    pane.id = `cdk-overlay-${nextUniqueId++}`;
    pane.classList.add('cdk-overlay-pane');
    this._overlayContainer.getContainerElement().appendChild(pane);

    return pane;
  }

  private _createPortalHost(pane: HTMLElement): DomPortalHost {
    return new DomPortalHost(pane, this._componentFactoryResolver, this._appRef, this._injector);
  }
}

```

### overlayRef
我很好奇, OverlayRef要继承PortalHost, 在构造函数里还要一个DomPortalHost, 搞什么事情!!!
首先, OverlayRef既然要成为PortalHost肯定要继承PortalHost interface, 这样才有attach, dettach这些方法
第二, 为何不直接用DomPortalHost来充当OverlayRef或者继承自DomPortalHost? 

```typescript
export class OverlayRef implements PortalHost {
  // 设置背景元素, 默认为空
  private _backdropElement: HTMLElement | null = null;
  // 背景元素点击事件
  private _backdropClick: Subject<any> = new Subject();
  // todo
  private _attachments = new Subject<void>();
  // todo
  private _detachments = new Subject<void>();

  constructor(
      // 新建的 DomPortalHost, 里面也有下面的overlayElement
      private _portalHost: PortalHost,
      // overlay HostElement
      private _pane: HTMLElement,
      private _config: OverlayConfig,
      private _ngZone: NgZone) {

    if (_config.scrollStrategy) {
      _config.scrollStrategy.attach(this);
    }
  }

  get overlayElement(): HTMLElement {
    return this._pane;
  }
  // 把一个Portal放在overlay上
  attach(portal: Portal<any>): any {
    // 这一句就已经把这个Portal创建好并放在了HostElement里面了
    let attachResult = this._portalHost.attach(portal);
    // todo
    if (this._config.positionStrategy) {
      this._config.positionStrategy.attach(this);
    }

    // Update the pane element with the given configuration.
    this._updateStackingOrder();
    this.updateSize();
    this.updateDirection();
    this.updatePosition();

    if (this._config.scrollStrategy) {
      this._config.scrollStrategy.enable();
    }

    // Enable pointer events for the overlay pane element.
    this._togglePointerEvents(true);

    if (this._config.hasBackdrop) {
      this._attachBackdrop();
    }

    if (this._config.panelClass) {
      // We can't do a spread here, because IE doesn't support setting multiple classes.
      if (Array.isArray(this._config.panelClass)) {
        this._config.panelClass.forEach(cls => this._pane.classList.add(cls));
      } else {
        this._pane.classList.add(this._config.panelClass);
      }
    }

    // Only emit the `attachments` event once all other setup is done.
    this._attachments.next();

    return attachResult;
  }

  /**
   * Detaches an overlay from a portal.
   * @returns The portal detachment result.
   */
  detach(): any {
    this.detachBackdrop();

    // When the overlay is detached, the pane element should disable pointer events.
    // This is necessary because otherwise the pane element will cover the page and disable
    // pointer events therefore. Depends on the position strategy and the applied pane boundaries.
    this._togglePointerEvents(false);

    if (this._config.positionStrategy && this._config.positionStrategy.detach) {
      this._config.positionStrategy.detach();
    }

    if (this._config.scrollStrategy) {
      this._config.scrollStrategy.disable();
    }

    const detachmentResult = this._portalHost.detach();

    // Only emit after everything is detached.
    this._detachments.next();

    return detachmentResult;
  }

  /**
   * Cleans up the overlay from the DOM.
   */
  dispose(): void {
    if (this._config.positionStrategy) {
      this._config.positionStrategy.dispose();
    }

    if (this._config.scrollStrategy) {
      this._config.scrollStrategy.disable();
    }

    this.detachBackdrop();
    this._portalHost.dispose();
    this._attachments.complete();
    this._backdropClick.complete();
    this._detachments.next();
    this._detachments.complete();
  }

  hasAttached(): boolean {
    return this._portalHost.hasAttached();
  }

  /**
   * Returns an observable that emits when the backdrop has been clicked.
   */
  backdropClick(): Observable<void> {
    return this._backdropClick.asObservable();
  }

  /** Returns an observable that emits when the overlay has been attached. */
  attachments(): Observable<void> {
    return this._attachments.asObservable();
  }

  /** Returns an observable that emits when the overlay has been detached. */
  detachments(): Observable<void> {
    return this._detachments.asObservable();
  }

  /**
   * Gets the current config of the overlay.
   */
  getConfig(): OverlayConfig {
    return this._config;
  }

  /** Updates the position of the overlay based on the position strategy. */
  updatePosition() {
    if (this._config.positionStrategy) {
      this._config.positionStrategy.apply();
    }
  }

  /** Updates the text direction of the overlay panel. */
  private updateDirection() {
    this._pane.setAttribute('dir', this._config.direction!);
  }

  /** Updates the size of the overlay based on the overlay config. */
  updateSize() {
    if (this._config.width || this._config.width === 0) {
      this._pane.style.width = formatCssUnit(this._config.width);
    }

    if (this._config.height || this._config.height === 0) {
      this._pane.style.height = formatCssUnit(this._config.height);
    }

    if (this._config.minWidth || this._config.minWidth === 0) {
      this._pane.style.minWidth = formatCssUnit(this._config.minWidth);
    }

    if (this._config.minHeight || this._config.minHeight === 0) {
      this._pane.style.minHeight = formatCssUnit(this._config.minHeight);
    }

    if (this._config.maxWidth || this._config.maxWidth === 0) {
      this._pane.style.maxWidth = formatCssUnit(this._config.maxWidth);
    }

    if (this._config.maxHeight || this._config.maxHeight === 0) {
      this._pane.style.maxHeight = formatCssUnit(this._config.maxHeight);
    }
  }

  /** Toggles the pointer events for the overlay pane element. */
  private _togglePointerEvents(enablePointer: boolean) {
    this._pane.style.pointerEvents = enablePointer ? 'auto' : 'none';
  }

  /** Attaches a backdrop for this overlay. */
  private _attachBackdrop() {
    this._backdropElement = document.createElement('div');
    this._backdropElement.classList.add('cdk-overlay-backdrop');

    if (this._config.backdropClass) {
      this._backdropElement.classList.add(this._config.backdropClass);
    }

    // Insert the backdrop before the pane in the DOM order,
    // in order to handle stacked overlays properly.
    this._pane.parentElement!.insertBefore(this._backdropElement, this._pane);

    // Forward backdrop clicks such that the consumer of the overlay can perform whatever
    // action desired when such a click occurs (usually closing the overlay).
    this._backdropElement.addEventListener('click', () => this._backdropClick.next(null));

    // Add class to fade-in the backdrop after one frame.
    requestAnimationFrame(() => {
      if (this._backdropElement) {
        this._backdropElement.classList.add('cdk-overlay-backdrop-showing');
      }
    });
  }

  /**
   * Updates the stacking order of the element, moving it to the top if necessary.
   * This is required in cases where one overlay was detached, while another one,
   * that should be behind it, was destroyed. The next time both of them are opened,
   * the stacking will be wrong, because the detached element's pane will still be
   * in its original DOM position.
   */
  private _updateStackingOrder() {
    if (this._pane.nextSibling) {
      this._pane.parentNode!.appendChild(this._pane);
    }
  }

  /** Detaches the backdrop (if any) associated with the overlay. */
  detachBackdrop(): void {
    let backdropToDetach = this._backdropElement;

    if (backdropToDetach) {
      let finishDetach = () => {
        // It may not be attached to anything in certain cases (e.g. unit tests).
        if (backdropToDetach && backdropToDetach.parentNode) {
          backdropToDetach.parentNode.removeChild(backdropToDetach);
        }

        // It is possible that a new portal has been attached to this overlay since we started
        // removing the backdrop. If that is the case, only clear the backdrop reference if it
        // is still the same instance that we started to remove.
        if (this._backdropElement == backdropToDetach) {
          this._backdropElement = null;
        }
      };

      backdropToDetach.classList.remove('cdk-overlay-backdrop-showing');

      if (this._config.backdropClass) {
        backdropToDetach.classList.remove(this._config.backdropClass);
      }

      backdropToDetach.addEventListener('transitionend', finishDetach);

      // If the backdrop doesn't have a transition, the `transitionend` event won't fire.
      // In this case we make it unclickable and we try to remove it after a delay.
      backdropToDetach.style.pointerEvents = 'none';

      // Run this outside the Angular zone because there's nothing that Angular cares about.
      // If it were to run inside the Angular zone, every test that used Overlay would have to be
      // either async or fakeAsync.
      this._ngZone.runOutsideAngular(() => {
        setTimeout(finishDetach, 500);
      });
    }
  }
}

function formatCssUnit(value: number | string) {
  return typeof value === 'string' ? value as string : `${value}px`;
}

```