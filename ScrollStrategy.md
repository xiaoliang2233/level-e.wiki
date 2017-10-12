### ScrollStrategy

```typescript
/**
 * 为每个单独的overlay定制一个strategy来控制滚动事件, 具体的strategy需要实现这个接口
 */
export interface ScrollStrategy {
  enable: () => void;  // 为strategy类订阅滚动事件, 并定义事件发生时的行为(通常是对overlayRef操作)
  disable: () => void; // 取消滚动订阅!
  attach: (overlayRef: OverlayRef) => void;  // 为strategy类添加一个overlay
}
```

### CloseScrollStrategy 
当用户进行滚动的时候, 进行overlay.detach来关闭这个overlay
```typescript
  enable() { // 简化过了 _scrollDispatcher是构造函数里的参数, scrollDispatcher滚动事件的分发器
      this._scrollSubscription = this._scrollDispatcher.scrolled(0).subscribe(() => {
        this._overlayRef.detach();
        this.disable(); // 对_scrollSubscription进行unsubscribe操作
      });
  }
```

### NoopScrollStrategy

NoopScrollStrategy什么也不做(就是滚动的时候, 不会对overlayRef进行操作的), 是OverlayConfig默认的scrollStrategy
```typescript
export class NoopScrollStrategy implements ScrollStrategy {
  enable() { }
  disable() { }
  attach() { }
}
```

### BlockScrollStrategy

BlockScrollStrategy, 当overlay激活的时候, 禁止滚动! (有点意思! 很有用!)
```typescript
export class BlockScrollStrategy implements ScrollStrategy {
  private _previousHTMLStyles = { top: '', left: '' };
  private _previousScrollPosition: { top: number, left: number };
  private _isEnabled = false;

  constructor(private _viewportRuler: ViewportRuler) { }
  // 不需要添加一个overlayRef
  attach() { }

  enable() {
    // 允许进行BlockScrollStrategy
    if (this._canBeEnabled()) {
      // html标签
      const root = document.documentElement;

      this._previousScrollPosition = this._viewportRuler.getViewportScrollPosition();

      // Cache the previous inline styles in case the user had set them.
      this._previousHTMLStyles.left = root.style.left || '';
      this._previousHTMLStyles.top = root.style.top || '';

      // Note: we're using the `html` node, instead of the `body`, because the `body` may
      // have the user agent margin, whereas the `html` is guaranteed not to have one.
      root.style.left = `${-this._previousScrollPosition.left}px`;
      root.style.top = `${-this._previousScrollPosition.top}px`;
      root.classList.add('cdk-global-scrollblock');
      this._isEnabled = true;
    }
  }

  disable() {
    if (this._isEnabled) {
      this._isEnabled = false;
      document.documentElement.style.left = this._previousHTMLStyles.left;
      document.documentElement.style.top = this._previousHTMLStyles.top;
      document.documentElement.classList.remove('cdk-global-scrollblock');
      window.scroll(this._previousScrollPosition.left, this._previousScrollPosition.top);
    }
  }
  // 判断能不能使用BlockScrollStrategy(阻塞滚动策略)
  private _canBeEnabled(): boolean {
    // 这个策略的方式是在html标签上进行添加类, 用css行为来实现BlockScroll, 另外, 我们的每个Strategy为一个overlay服务, 所以可能存在多个BlockScrollStrategy同时存在, 所以要提前判断是不是已经有了实现BlockScroll的css类
    if (document.documentElement.classList.contains('cdk-global-scrollblock') || this._isEnabled) {
      return false;
    }
    // 另外就要看一看body的实际高度和宽度是不是比屏幕本身大, 任意一个方向比屏幕宽度大, 就可以使用BlockScrollStrategy
    // 为何不用html? 
    const body = document.body;
    const viewport = this._viewportRuler.getViewportRect();
    return body.scrollHeight > viewport.height || body.scrollWidth > viewport.width;
  }
}


```