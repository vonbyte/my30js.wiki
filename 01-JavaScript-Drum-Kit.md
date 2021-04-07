# 01 JavaScript Drum Kit

## What I learned

### the `<kbd>` tag

The HTML Keyboard Input element (`<kbd>`) represents a span of inline text denoting textual user input from a keyboard, voice input, or any other text entry device. By convention, the user agent defaults to rendering the contents of a `<kbd>` element using its default monospace font, although this is not mandated by the HTML standard.

Source: [Mozilla](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/kbd)

### the `transitionend`-Event
The transitionend event is fired when a CSS transition has completed. In the case where a transition is removed before completion, such as if the transition-property is removed or display is set to none, then the event will not be generated.

The transitionend event is fired in both directions - as it finishes transitioning to the transitioned state, and when it fully reverts to the default or non-transitioned state. If there is no transition delay or duration, if both are 0s or neither is declared, there is no transition, and none of the transition events are fired.  If the transitioncancel event is fired, the transitionend event will not fire.
Source: [Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/transitionend_event)

## Improve legacy code of original
### `e.(keyCode)`
KeyCode was deprecated because in practice it was “inconsistent across platforms and even the same implementation on different operating systems or using different localizations.” The new recommendation is to use key or code. However browsers currently still have better support for keyCode.
Source: [Medium](https://devstephen.medium.com/keyboardevent-key-for-cross-browser-key-press-check-61dbad0a067a)

## More
### BONUS: Adding click feature to the app
- Listening to click events on the divs
- Abstract the play function to be used with both keydown and click events
