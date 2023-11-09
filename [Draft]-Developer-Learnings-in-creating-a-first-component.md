November 2023


Component Events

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