## positionStrategy

为一个overlay定位位置, 一个是绝对定位GlobalPositionStrategy, 一个是相对定位ConnectedPositionStrategy. 两个都继承了PositionStrategy接口

### positionStrategy interface

```typescript
export interface PositionStrategy {
  // 添加overlay
  attach(overlay: OverlayRef): void;

  /** 更新位置 */
  apply(): void;

  // 当overlayRef进行detach操作的时候调用
  detach?(): void;

  /** 如果有必要的话, 清除position strategy 对DOM所做的所有修改 */
  dispose(): void;
}
```


### GlobalPositionStrategy

GlobalPositionStrategy是赋予overlay一个绝对位置

```typescript
export class GlobalPositionStrategy implements PositionStrategy {
  private _overlayRef: OverlayRef;
  
  private _cssPosition: string = 'static';
  // top, bottom, left, right的大小, flex的水平和垂直位置设置(_alignItems, _justifyContent), 还有宽度和高度
  private _topOffset: string = '';
  private _bottomOffset: string = '';
  private _leftOffset: string = '';
  private _rightOffset: string = '';
  private _alignItems: string = '';
  private _justifyContent: string = '';
  private _width: string = '';
  private _height: string = '';

  // overlay wrapper, 介于overlayContainer之中, 这个的目的是首先可以对div.overlayWrapper设置flex属性, 同时在overlay同级放置backdrop
  private _wrapper: HTMLElement | null = null;

  // 添加一个Overlay
  attach(overlayRef: OverlayRef): void {
    this._overlayRef = overlayRef;
  }
  // 设置top, 首先把bottom的值清空, 然后赋值, 最后把 alignItems(垂直)设置成flex-start(最上面)
  top(value: string = ''): this {
    this._bottomOffset = '';
    this._topOffset = value;
    this._alignItems = 'flex-start';
    return this;
  }

  //  设置left, 首先把right的值清空, 然后赋值, 最后把 justifyContent(水平)设置成flex-start(最左面)
  left(value: string = ''): this {
    this._rightOffset = '';
    this._leftOffset = value;
    this._justifyContent = 'flex-start';
    return this;
  }
  // 垂直设置成最下
  bottom(value: string = ''): this {
    this._topOffset = '';
    this._bottomOffset = value;
    this._alignItems = 'flex-end';
    return this;
  }

  // 水平设置成最右
  right(value: string = ''): this {
    this._leftOffset = '';
    this._rightOffset = value;
    this._justifyContent = 'flex-end';
    return this;
  }

  // 设置宽度
  width(value: string = ''): this {
    this._width = value;
    // 如果宽度为百分百的话, 设置left
    if (value === '100%') {
      this.left('0px');
    }
    return this;
  }

  // 设置高度
  height(value: string = ''): this {
    this._height = value;
    if (value === '100%') {
      this.top('0px');
    }
    return this;
  }
  //  水平居中, 并设置一定的偏移量
  centerHorizontally(offset: string = ''): this {
    this.left(offset);
    this._justifyContent = 'center';
    return this;
  }

  //  垂直居中, 并设置一定的偏移量
  centerVertically(offset: string = ''): this {
    this.top(offset);
    this._alignItems = 'center';
    return this;
  }

  // 部署上面设置的熟悉到overlayRef上
  apply(): void {
    // overlay(portalHost) 元素
    const element = this._overlayRef.overlayElement;

    // element.parentNode是overlay-container

    if (!this._wrapper && element.parentNode) {
      this._wrapper = document.createElement('div');
      // 有关cdk-global-overlay-wrapper类的css在下面
      this._wrapper.classList.add('cdk-global-overlay-wrapper');
      // overlay-wrapper放在了 overlayRef之前
      element.parentNode.insertBefore(this._wrapper, element);
      // 把overlayRef移动到overlay-wrapper里面去
      this._wrapper.appendChild(element);
    }

    // 获取overlay的style对象 
    let styles = element.style;

    // overlay-wrapper的style对象
    let parentStyles = (element.parentNode as HTMLElement).style;

    styles.position = this._cssPosition;
    styles.marginTop = this._topOffset;
    styles.marginLeft = this._leftOffset;
    styles.marginBottom = this._bottomOffset;
    styles.marginRight = this._rightOffset;
    styles.width = this._width;
    styles.height = this._height;
    
    // overlay-wrapper设置flex属性
    parentStyles.justifyContent = this._justifyContent;
    parentStyles.alignItems = this._alignItems;
  }
  // 移除overlay-wrapper, 移除之后好像连着overlayRef也没有了呀(这里的没有, 我觉得只是从dom树中移除, 并没有销毁操作)
  dispose(): void {
    if (this._wrapper && this._wrapper.parentNode) {
      this._wrapper.parentNode.removeChild(this._wrapper);
      this._wrapper = null;
    }
  }
}
```

cdk-global-overlay-wrapper类的CSS

```SCSS
  .cdk-global-overlay-wrapper {
    display: flex;
    position: absolute;
    z-index: $cdk-z-index-overlay; // default 1000
  }
```
### ConnectedPositionStrategy

ConnectedPositionStrategy赋予overlay一个相对位置


