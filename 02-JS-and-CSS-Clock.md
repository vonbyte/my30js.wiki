# What I learned

## Dev Tools
* One can use the arrow keys to increase/decrease number (e.g. (xxxdeg)
* Arrow-Keys only: in-/decrease by 1
* Arrow-Keys with shift: in-/decrease by 10

## CSS
### Transform
* `transform-origin 100%` rotates an element around its right endpoint
### `cubix-bezier()`-function
* The function takes four parameters: `cubic-bezier(P1_x, P1_y, P2_x, P2_y)`
* P1_x is (0, 0) and represents the initial time and the initial state, P2_y is (1, 1) and represents the final time and the final state. 
* They can only be between 0 and 1.
* For a "Bounce-Back" effect: use a P1_y-value > 1


# More

## BONUS by me
### Improve flickering on 0 seconds/minutes/hours
* Implement if-statements for each handle on 90 degrees to remove transition by adding notransition class.
* Implement if-statements for each handle on 96 degrees to re-add transition by removing notransition class.

## Links and Resources
* [DevTools Shortcuts](https://developer.chrome.com/docs/devtools/shortcuts/)