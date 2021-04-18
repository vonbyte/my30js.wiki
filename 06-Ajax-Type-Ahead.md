# Lessons learned and refreshed

## javaScript

### `fetch()-API`
* allows to make network requests similar to XMLHttpRequest (XHR). 
* The main difference is that the Fetch API uses Promises, which enables a simpler and cleaner API, avoiding callback hell and having to remember the complex API of XMLHttpRequest.

### match regex with variable
* create `new RegExp()` with variable

### `change`-event
* only fires when focus out of input
* for triggering on every keystroke use the `keyup`-event

# More

## Regex

### Word boundary `\b`

* Matches at a position that is followed by a word character but not preceded by a word character, or that is preceded by a word character but not followed by a word character.
* `\b.` matches `a`,` ` , and `d` in `abc def`.

### Word boundary `\B`	
* Matches at a position that is preceded and followed by a word character, or that is not preceded and not followed by a word character.
* `\B.` matches `b`, `c`, `e`, and `f` in `abc def`.

## Links
* [Fetch-API MDN](https://developer.mozilla.org/de/docs/Web/API/Fetch_API)
