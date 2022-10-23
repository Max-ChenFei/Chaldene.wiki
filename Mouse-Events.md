## Mouse Events and orders 
* mousedown/mouseup  
Mouse button is clicked/released over an element.
* mouseenter/ mouseleave 
 the `mouseenter` event only triggers when the mouse pointer enters the selected element.  
 the `mouseover` event is triggered if a mouse pointer enters any child elements as well.  
 The mouseleave event is fired at an [Element](https://developer.mozilla.org/en-US/docs/Web/API/Element) when the cursor of a pointing device (usually a mouse) is moved out of it.  
 [examle](http://jsfiddle.net/ZCWvJ/7/)
* mouseover/mouseout (bubble)
The `mouseover` event is fired at an Element when a pointing device (such as a mouse or trackpad) is used to move the cursor onto the element or one of its child elements.

mouseleave and [mouseout](https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseout_event) are similar but differ in that mouseleave does not bubble and mouseout does. This means that mouseleave is fired when the pointer has exited the element and all of its descendants, whereas mouseout is fired when the pointer leaves the element or leaves one of the element's descendants (even if the pointer is still within the element).

* Mouse move  
Every mouse move over an element triggers that event.

> Drawing with mouse events (https://developer.mozilla.org/en-US/docs/Web/API/Element/mousemove_event)
* Mouse click  
(mousedown->mouseup->mouseclick)
* Mouse dblclick  
(mousedown->mouseup->mouseclick->mousedown->mouseup->click->dblclick
* contextmenu
Triggers when the right mouse button is pressed. There are other ways to open a context menu, e.g. using a special keyboard key, it triggers in that case also, so it’s not exactly the mouse event.

>https://javascript.info/mouse-events-basics  
>[javascripttutorial.net/javascript-dom/javascript-mouse-events/](https://www.javascripttutorial.net/javascript-dom/javascript-mouse-events/)  
>As you can see, the click events always take place before the dblclick event. If you register both click and dblclick event handlers on the same element, you will not know exactly what user actually has clicked or double-clicked the element.

> The `mousemove` event fires repeatedly when you move the mouse cursor around an element. Even when you move the mouse one pixel, the mousemove event still fires. It will cause the page slow, therefore, you only register mousemove event handler only when you need it and immediately remove the event handler as soon as it is no longer used, like this:
```
element.onmousemove = mouseMoveEventHandler;
// ...
//  later, no longer use
element.onmousemove = null;
```

If you depress the mouse button on an element and move your mouse off the element, and then release the mouse button. The only mousedown event fires on the element.

Likewise, if you depress the mouse button, move the mouse over the element, and release the mouse button, the only mouseup event fires on the element.

In both cases, the click event never fires.

## Modifiers: shift, alt, ctrl and meta  
Modifier keys (true if pressed): altKey, ctrlKey, shiftKey and metaKey (Mac).

If you want to handle Ctrl, then don’t forget Mac users, they usually use Cmd, so it’s better to check if (e.metaKey || e.ctrlKey).