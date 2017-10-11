### PortalHost

```typescript
export interface PortalHost {
  attach(portal: Portal<any>):any;
  detach():any;// 一个portalHost只能同时让一个portal来attach
  dispose(): void; // 在PortalHostDirective的OnDestroy里有一句 super.dispose(), 在DomPortalHost里有在dispose()函数里调用super.dispose(), 推断还有别的地方会调用这个函数
  hasAttached(): boolean;
}
```
### BasePortalHost

BasePortalHost类只是实现了PortalHost接口, 但它还是抽象类, 它又两个抽象函数需要继承它的类实现
```typescript
  // 这两个方法是抽象的, 因为DomPortalHost和PortalHostDirective 在添加portal的时候会有不同的操作
  abstract attachComponentPortal<T>(portal: ComponentPortal<T>): ComponentRef<T>;

  abstract attachTemplatePortal<C>(portal: TemplatePortal<C>): EmbeddedViewRef<C>;

```
### DomPortalHost

DomPortalHost继承了BasePortalHost

```typescript
// 构造函数
constructor(
  // domPortalHost不同于BasePortalHost的地方是, 你需要制定一个element, 新创建的组件都被此element.appendChild
  // 如果是attachComponentPortal,  创建一个组件之后得到的ComponentRef, ComponentRef.hostView.rootNodes[0]就是这个组件的完整Dom
  //
  private _hostDomElement: Element,
  // ComponentFactoryResolver里就一个方法resolveComponentFactory, 返回一个componentFactory
  private _componentFactoryResolver: ComponentFactoryResolver,
  // applicationRef有attachView和dettachView, 当创建好的组件要加载到视图层时, 和从视图层移除的时候需要用到这个, 没有ViewContainerRef的时候会用到
  private _appRef: ApplicationRef,
  // 要传进来一个Injector, 如果portal中没有Injector就使用传进来的Injector
  private _defaultInjector: Injector
){
  super();// BasePortalHost没有显式的构造函数
}
```
看看函数的实现
```typescript
  attachComponentPortal<T>(portal: ComponentPortal<T>): ComponentRef<T> {
    let componentFactory = this._componentFactoryResolver.resolveComponentFactory(portal.component);
    let componentRef: ComponentRef<T>;
    if (portal.viewContainerRef) {
      componentRef = portal.viewContainerRef.createComponent(
          componentFactory,
          portal.viewContainerRef.length,
          portal.injector || portal.viewContainerRef.parentInjector);

      this.setDisposeFn(() => componentRef.destroy());
    } else {
      componentRef = componentFactory.create(portal.injector || this._defaultInjector);
      this._appRef.attachView(componentRef.hostView);
      this.setDisposeFn(() => {
        this._appRef.detachView(componentRef.hostView);
        componentRef.destroy();
      });
    }
    // 上面的代码已经创建了一个组件, 现在要加载到指定的dom上了
    this._hostDomElement.appendChild(this._getComponentRootNode(componentRef));

    return componentRef;
  }
 
  attachTemplatePortal<C>(portal: TemplatePortal<C>): EmbeddedViewRef<C> {
    let viewContainer = portal.viewContainerRef;
    let viewRef = viewContainer.createEmbeddedView(portal.templateRef, portal.context);
    // 这里, 我还不太清楚为何要进行一次检测
    // 猜测, 有可能是因为要先创建出来, 之后才能移动到指定的element下
    viewRef.detectChanges();

    viewRef.rootNodes.forEach(rootNode => this._hostDomElement.appendChild(rootNode));

    this.setDisposeFn((() => {
      let index = viewContainer.indexOf(viewRef);
      if (index !== -1) {
        viewContainer.remove(index);
      }
    }));

    return viewRef;
  }
   // 原封不动的展示一下
   /** Gets the root HTMLElement for an instantiated component. */
  private _getComponentRootNode(componentRef: ComponentRef<any>): HTMLElement {
    return (componentRef.hostView as EmbeddedViewRef<any>).rootNodes[0] as HTMLElement;
  }
```

### PortalHostDirective

PortalHostDirective也继承了BasePortalHost, 但它就没有那么多事情了
```typescript
 constructor(
      // 指令需要的参数都有的
      private _componentFactoryResolver: ComponentFactoryResolver,
      private _viewContainerRef: ViewContainerRef) {
    super();
  }

```

#### 推断, 动态加载组件的时候, Injector是我们需要手动传进去的
如果是用ComponentFactory.create创建组件的时候, Injector是必传的;
```typescript
// ComponentFactory Class
create(injector: Injector, projectableNodes?: any[][], rootSelectorOrNode?: string|any, ngModule?: NgModuleRef<any>): ComponentRef<C>
//  Creates a new component.
```

 如果是viewContainerRef.createComponent创建组件的时候ComponentFactory是必传的, 但Injector不是, 但viewContainerRef自己不仅有Injector还有parantInjector. 所以最终创建组件的时候还是要有Injector的.  

```typescript
// viewContainerRef 
createComponent<C>(componentFactory: ComponentFactory<C>, index?: number, injector?: Injector, projectableNodes?: any[][], ngModule?: NgModuleRef<any>): ComponentRef<C>
```
Instantiates a single Component and inserts its Host View into this container at the specified index.

The component is instantiated using its ComponentFactory which can be obtained via ComponentFactoryResolver.

If index is not specified, the new View will be inserted as the last View in the container.

You can optionally specify the Injector that will be used as parent for the Component.

Returns the ComponentRef of the Host View created for the newly instantiated Component.

即使viewContainerRef.createComponent不需要传, 我看着人家也是加上了一句portal.injector || portal.viewContainerRef.parentInjector , 我觉得是它希望先不使用默认的Injector

ComponentFactory.create这个创建好的组件a用applicationRef.attachView(a)来加到dom上

为何有两种不同方式创建组件? 因为如果创建Portal(说的是ComponentPortal)的时候, 除了组件之外, 还可以指定一个viewContainerRef进去

templatePortal 这个类被一个TemplatePortalDirective指令继承了, 指令本来就可以注入viewConainterRef和TemplateRef, 所以不存在没有viewConainterRef的情况.