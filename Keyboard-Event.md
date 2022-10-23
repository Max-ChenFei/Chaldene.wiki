> https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent  
KeyboardEvent objects describe a user interaction with the keyboard; each event describes a single interaction between the user and a key (or combination of a key with modifier keys) on the keyboard. The event type ([keydown](https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event), [keypress](https://developer.mozilla.org/en-US/docs/Web/API/Element/keypress_event), or [keyup](https://developer.mozilla.org/en-US/docs/Web/API/Element/keyup_event)) identifies what kind of keyboard activity occurred.

repeatedly 
* keydown  
fires when you press a key on the keyboard and fires repeatedly while you’re holding down the key.
* Keypress (deprecated)
* Keyup  
fires when you release a key on the keyboard.

> https://www.javascripttutorial.net/javascript-dom/javascript-keyboard-events/

When you press a character key on the keyboard, the keydown, keypress, and keyup events are fired sequentially. However, if you press a non-character key, only the keydown and keyup events are fired.

The keyboard event object has two important properties: key and code  properties that allow you to detect which key has been pressed.

The key property returns the value of the key pressed while the code represents a physical key on the keyboard.