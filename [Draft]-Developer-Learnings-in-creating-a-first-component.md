### November 2023
These are notes I've written when working on my first component, which was the Link component.

**Component Events**

Emit custom events instead of handling it with event handlers (i.e. `clickHandler`, `blurHandler`, `focusHandler`).


Declare
```javascript
  /**
   * Emitted when the link loses focus.
   */
  @Event() gcdsBlur!: EventEmitter<void>;
```

and use
```javascript
onBlur={() => this.gcdsBlur.emit()}
```