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
由此, 来认识一下overlay和overlayRef, overlay应该就是一个面板, 这里面有我们动态加载的内容. overlayRef就是一个工具类, 用操作这个面板的. 因此, overlayRef 其实是一个 PortalHost, 但overlay是不是Portal呢? 不是, overlay就是一个面板而已, Portal是我们额外给定的, 然后通过overlayRef操作来展示或者移除到这个overlay之中的;

overlayContainer是什么? overlay通过overlayRef来承载portal, 那么承载多个portal就需要多个overlay了, 所有的overlay都被限定在overlayContainer之中, 意思就是overlayContainer就是一个容纳overlay的容器
