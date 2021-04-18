# Lessons learned

## JavaScript

### `Array.sort` 
* will produce an incorrect result when sorting numbers.
* provide a "compare function"
* This method changes the original array.

### `Array.reduce` 
* Executes a provided function for each value of the array (from left-to-right).
* The return value of the function is stored in an accumulator (result/total).
* Does not execute the function for array elements without values.
* Does not change the original array.

## Workflow

### `console.table`
* clean table print-out for arrays or objects

# More

## Browser compatibility
* [filter()](https://caniuse.com/?search=Array%20filter)
* [map()](https://caniuse.com/?search=Array%20map)
* [sort()](https://caniuse.com/?search=Array%20sort)
* [reduce()](https://caniuse.com/?search=Array%20reduce)
