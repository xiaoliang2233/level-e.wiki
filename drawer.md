##drawer 

抽屉, 边侧导航

### MatDrawerContent Component

这个组件可以不使用, 主要mat-drawer-container里的具体模板里有一个ng-content标签, 你可以写裸内容写在container里, 如果有此组件, 会覆盖掉裸内容

```typescript
@Component({
  moduleId: module.id,
  selector: 'mat-drawer-content',
  template: '<ng-content></ng-content>',
  host: {
    'class': 'mat-drawer-content',
    '[style.marginLeft.px]': '_margins.left',
    '[style.marginRight.px]': '_margins.right',
  },
  changeDetection: ChangeDetectionStrategy.OnPush,
  encapsulation: ViewEncapsulation.None,
  preserveWhitespaces: false,
})
export class MatDrawerContent implements AfterContentInit {
 /**
   * Margins to be applied to the content. These are used to push / shrink the drawer content when a
   * drawer is open. We use margin rather than transform even for push mode because transform breaks
   * fixed position elements inside of the transformed element.
   */
  _margins: {left: number, right: number} = {left: 0, right: 0};

  constructor(
      private _changeDetectorRef: ChangeDetectorRef,
      /** 注入自己的父组件 */
      @Inject(forwardRef(() => MatDrawerContainer)) private _container: MatDrawerContainer) {
  }

  ngAfterContentInit() {
    /** _contentMargins = new Subject<{left: number, right: number}>(); */
    this._container._contentMargins.subscribe(margins => {
      /** 获得到的margin值直接赋值到host元素上, 目的是给drawer提供空间, 或者关闭drawe, 此时margin又返回为0了都 */
      this._margins = margins;
      /** OnPush下的组件使用 red.detectChanges()是不会有任何效果的, 使用ref.markForCheck代替 */
      this._changeDetectorRef.markForCheck();
    });
  }
}
```

### MatDrawer

代表了一个drawer, 可以被 drawer container打开

```typescript

/**
 * This component corresponds to a drawer that can be opened on the drawer container.
 */
@Component({
  moduleId: module.id,
  selector: 'mat-drawer',
  exportAs: 'matDrawer',
  /** 内容也是自己定义的 */
  template: '<ng-content></ng-content>',
  animations: [
    trigger('transform', [
      state('open, open-instant', style({
        transform: 'translate3d(0, 0, 0)',
        visibility: 'visible',
      })),
      state('void', style({
        visibility: 'hidden',
      })),
      transition('void => open-instant', animate('0ms')),
      transition('void <=> open, open-instant => void',
          animate('400ms cubic-bezier(0.25, 0.8, 0.25, 1)'))
    ])
  ],
  host: {
    'class': 'mat-drawer',
    '[@transform]': '_animationState',
    '(@transform.start)': '_onAnimationStart($event)',
    '(@transform.done)': '_onAnimationEnd($event)',
    '(keydown)': 'handleKeydown($event)',
    // must prevent the browser from aligning text based on value
    '[attr.align]': 'null',
    '[class.mat-drawer-end]': 'position === "end"',
    '[class.mat-drawer-over]': 'mode === "over"',
    '[class.mat-drawer-push]': 'mode === "push"',
    '[class.mat-drawer-side]': 'mode === "side"',
    'tabIndex': '-1',
  },
  changeDetection: ChangeDetectionStrategy.OnPush,
  encapsulation: ViewEncapsulation.None,
  preserveWhitespaces: false,
})
export class MatDrawer implements AfterContentInit, OnDestroy {
  private _focusTrap: FocusTrap;
  private _elementFocusedBeforeDrawerWasOpened: HTMLElement | null = null;

  /** Whether the drawer is initialized. Used for disabling the initial animation. */
  private _enableAnimations = false;

  /** drawer放在哪里, 默认是左边, 只有左边和右边两种 */
  @Input()
  get position(): 'start' | 'end' { return this._position; }
  set position(value) {
    // 如果是'end'才是'end'其它的默认成'start'
    value = value === 'end' ? 'end' : 'start';
    // _position默认是'start', 如果变成'end'就发送两个事件出去, 实例中还没见订阅这两个事件的
    if (value != this._position) {
      this._position = value;
      this.onAlignChanged.emit();
      this.onPositionChanged.emit();
    }
  }
  //  默认是左边
  private _position: 'start' | 'end' = 'start';

  /** drawer mode; one of 'over', 'push' or 'side'. */
  @Input()
  get mode(): 'over' | 'push' | 'side' { return this._mode; }
  set mode(value) {
    this._mode = value;
    this._modeChanged.next();
  }
  private _mode: 'over' | 'push' | 'side' = 'over';

  // 是否允许通过esc或者点击backdrop来关闭drawer, 默认是false, 即允许此操作
  @Input()
  get disableClose(): boolean { return this._disableClose; }
  set disableClose(value: boolean) { this._disableClose = coerceBooleanProperty(value); }
  private _disableClose: boolean = false;

  // drawer是否已经打开
  private _opened: boolean = false;

  /** How the sidenav was opened (keypress, mouse click etc.) */
  private _openedVia: FocusOrigin | null;

  /** Emits whenever the drawer has started animating. */
  _animationStarted = new EventEmitter<AnimationEvent>();

  /** Current state of the sidenav animation. */
  _animationState: 'open-instant' | 'open' | 'void' = 'void';

  /** Event emitted when the drawer open state is changed. */
  @Output() openedChange: EventEmitter<boolean> = new EventEmitter<boolean>();

  /** Event emitted when the drawer has been opened. */
  @Output('opened')
  get _openedStream(): Observable<void> {
    return RxChain.from(this.openedChange)
        .call(filter, o => o)
        .call(map, () => {})
        .result();
  }

  /** Event emitted when the drawer has been closed. */
  @Output('closed')
  get _closedStream(): Observable<void> {
    return RxChain.from(this.openedChange)
        .call(filter, o => !o)
        .call(map, () => {})
        .result();
  }

  /** Event emitted when the drawer's position changes. */
  @Output('positionChanged') onPositionChanged = new EventEmitter<void>();

  /**
   * An observable that emits when the drawer mode changes. This is used by the drawer container to
   * to know when to when the mode changes so it can adapt the margins on the content.
   */
  _modeChanged = new Subject();

  get _isFocusTrapEnabled(): boolean {
    // The focus trap is only enabled when the drawer is open in any mode other than side.
    return this.opened && this.mode !== 'side';
  }
  // _elementRef, 获取组件宽度用的;
  constructor(private _elementRef: ElementRef,
              private _focusTrapFactory: FocusTrapFactory,
              private _focusMonitor: FocusMonitor,
              @Optional() @Inject(DOCUMENT) private _doc: any) {
    this.openedChange.subscribe((opened: boolean) => {
      if (opened) {
        if (this._doc) {
          // _doc.activeElement 返回当前页面中获得焦点的元素, 有可能为null
          this._elementFocusedBeforeDrawerWasOpened = this._doc.activeElement as HTMLElement;
        }

        if (this._isFocusTrapEnabled && this._focusTrap) {
          this._focusTrap.focusInitialElementWhenReady();
        }
      } else {
        this._restoreFocus();
      }
    });
  }

  /**
   * If focus is currently inside the drawer, restores it to where it was before the drawer
   * opened.
   */
  private _restoreFocus() {
    const activeEl = this._doc && this._doc.activeElement;

    if (activeEl && this._elementRef.nativeElement.contains(activeEl)) {
      if (this._elementFocusedBeforeDrawerWasOpened instanceof HTMLElement) {
        this._focusMonitor.focusVia(this._elementFocusedBeforeDrawerWasOpened, this._openedVia);
      } else {
        this._elementRef.nativeElement.blur();
      }
    }

    this._elementFocusedBeforeDrawerWasOpened = null;
    this._openedVia = null;
  }

  ngAfterContentInit() {
    this._focusTrap = this._focusTrapFactory.create(this._elementRef.nativeElement);
    this._focusTrap.enabled = this._isFocusTrapEnabled;
    this._enableAnimations = true;
  }

  ngOnDestroy() {
    if (this._focusTrap) {
      this._focusTrap.destroy();
    }
  }

  /**
   *  drawer is 在开启状态. 如果在mat-drawer上直接写上opened, 会触发 this.toggle(false), 然后默认就变成了打开了!
   */
  @Input()
  get opened(): boolean { return this._opened; }
  set opened(v: boolean) {
    this.toggle(coerceBooleanProperty(v));
  }

  /**
   * Open the drawer.
   * @param openedVia Whether the drawer was opened by a key press, mouse click or programmatically.
   * Used for focus management after the sidenav is closed.
   */
  open(openedVia?: FocusOrigin): Promise<MatDrawerToggleResult> {
    return this.toggle(true, openedVia);
  }

  /** Close the drawer. */
  close(): Promise<MatDrawerToggleResult> {
    return this.toggle(false);
  }

  /**
   * Toggle this drawer.
   * @param isOpen Whether the drawer should be open.
   * @param openedVia Whether the drawer was opened by a key press, mouse click or programmatically.
   * Used for focus management after the sidenav is closed.
   */
  toggle(isOpen: boolean = !this.opened, openedVia: FocusOrigin = 'program'):
    Promise<MatDrawerToggleResult> {

    this._opened = isOpen;

    if (isOpen) {
      this._animationState = this._enableAnimations ? 'open' : 'open-instant';
      this._openedVia = openedVia;
    } else {
      this._animationState = 'void';
      this._restoreFocus();
    }

    if (this._focusTrap) {
      this._focusTrap.enabled = this._isFocusTrapEnabled;
    }

    // TODO(crisbeto): This promise is here for backwards-compatibility.
    // It should be removed next time we do breaking changes in the drawer.
    return new Promise(resolve => {
      first.call(isOpen ? this.onOpen : this.onClose).subscribe(resolve);
    });
  }

  /**
   * Handles the keyboard events. 在host元素上注册的方法 (keydown) : handleKeydown($event)
   */
  handleKeydown(event: KeyboardEvent) {
    // 如果是点击esc键 并且 允许通过esc键或者点击backdrop元素来关闭drawer时, 才关闭此drawer
    if (event.keyCode === ESCAPE && !this.disableClose) {
      // 关闭!
      this.close();
      // 阻止事件冒泡, 防止父级元素也收到该事件
      event.stopPropagation();
    }
  }

  _onAnimationStart(event: AnimationEvent) {
    this._animationStarted.emit(event);
  }
  // 当动画结束的时候触发该函数
  _onAnimationEnd(event: AnimationEvent) {
    const {fromState, toState} = event;
    // 如果是打开, emit一个true给openedChange
    if (toState.indexOf('open') === 0 && fromState === 'void') {
      // 在constructor里订阅了
      this.openedChange.emit(true);
    } else if (toState === 'void' && fromState.indexOf('open') === 0) {
      this.openedChange.emit(false);
    }
  }
  // 获取自身元素的宽度, 如果模板里只写了 <mat-drawer></mat-drawer>, nativeElement 好像不存在
  get _width() {
    return this._elementRef.nativeElement ? (this._elementRef.nativeElement.offsetWidth || 0) : 0;
  }
}

```