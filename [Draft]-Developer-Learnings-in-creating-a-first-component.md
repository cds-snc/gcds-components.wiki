# November 2023


**Component Events**
Emit custom events instead of handling it with event handlers (i.e. clickHandler, blurHandler, focusHandler)
Declare
```
  /**
   * Emitted when the link loses focus.
   */
  @Event() gcdsBlur!: EventEmitter<void>;
```

and use
```
onBlur={() => this.gcdsBlur.emit()}
```