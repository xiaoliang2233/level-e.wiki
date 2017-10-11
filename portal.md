如果是用ComponentFactory.create创建组件的时候, Injector是必传的; 如果是viewContainerRef.createComponent创建组件的时候ComponentFactory是必传的, 但Injector不是, 但viewContainerRef自己不仅有Injector还有parantInjector. 所以最终创建组件的时候还是要有Injector的.  

即使viewContainerRef.createComponent不需要传, 我看着人家也是加上了一句portal.injector || portal.viewContainerRef.parentInjector , 我觉得是它希望先不使用默认的Injector

ComponentFactory.create这个创建好的组件a用applicationRef.attachView(a)来加到dom上

为何有两种不同方式创建组件? 因为如果创建Portal(说的是ComponentPortal)的时候, 除了组件之外, 还可以指定一个viewContainerRef进去

templatePortal 这个类被一个TemplatePortalDirective指令继承了, 指令本来就可以注入viewConainterRef和TemplateRef, 所以不存在没有viewConainterRef的情况.

DomPortalHost继承了BasePortalHost

PortalHostDirective也继承了BasePortalHost

```typescript
export interface PortalHost {
  attach(portal: Portal<any>):any;
  detach():any;// 一个portalHost只能同时让一个portal来attach
  dispose(): void; // 在PortalHostDirective的OnDestroy里有一句 super.dispose()
  hasAttached(): boolean;
}
```

BasePortalHost类只是实现了PortalHost接口, 但它还是抽象类, 它又两个抽象函数需要继承它的类实现
```typescript
  // 这两个方法是抽象的, 因为DomPortalHost和PortalHostDirective 在添加portal的时候会有不同的操作
  abstract attachComponentPortal<T>(portal: ComponentPortal<T>): ComponentRef<T>;

  abstract attachTemplatePortal<C>(portal: TemplatePortal<C>): EmbeddedViewRef<C>;

```


