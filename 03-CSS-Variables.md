# What I Learned

## HTML
### type "range"
* Shows a browser specific slider
* Supported by all modern browsers
* No Opera mini support
### type "color"
* Shows a browser specific color field with a pop-up color-picker
* Not supported by: IE11, Opera mini
* Fallback: textfied that validates the format
* Polyfill: [Color Input Polyfill](https://github.com/jonstipe/color-polyfill)

## CSS
### CSS Variables
* can easily be overwritten via JS (SASS variables not...)
* not supported by IE11 and Opera mini
* Polyfill: [CSS Variables Polyfill](https://gist.github.com/stramel/91d05253f801f771da38b3bc7d3c765f)
### Filters
* Still working draft
* Not supported by: IE11, Opera mini
* filters on SVG only supported by Firefox
* Poyfill cannot support IE10/11

## JavaScript
### Updating CSS variables
* the root-Element ist called via `document.documentElement`
* add a value via `style.setProperty` to the `--VARIABLE`
* do not forget the unit in case you need it (e.g. set a `data-attribute`)


# More

