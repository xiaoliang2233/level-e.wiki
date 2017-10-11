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
