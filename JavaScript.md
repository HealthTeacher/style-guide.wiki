Much of this was inspired by [idiomatic-js](https://github.com/necolas/idiomatic-js). Please add to this guide if you find any particular patterns or styles that we've adopted internally.

## Table of Contents
1. [General](#general)
1. [Naming](#naming)
1. [Marionette](#marionette)

## General
- We lint all our JavaScript with [StandardJS](https://standardjs.com).

## Naming
- JavaScript hooks should follow the `js-myJsHook` pattern.
- Testing hooks should follow the `qa-myTestHook` pattern.
- Do *NOT* apply styles to `js-` or `qa-` prefixed classes.

## Marionette
- Label `View`s with `className` exclusively, not `id`.
- Order view properties/methods as follows:
  1. View properties (alphabetically)
  1. Child view properties (alphabetically)
  1. Marionette methods (by lifecycle of the view)
  1. Custom methods (alphabetically)

## React
- Use `static propTypes` and `static defaultProps` at the top of React classes. (This does not work in the teacher app currently)
- Use class fields for functions in React classes when you need the correct context of `this`
```js
class MyComponent extends React.Component {
  static propTypes = {
    ...
  };
  
  static defaultProps = {
    ...
  };
  
  functionName = () => {
    ...
  };

  render() {
    ...
  }
}
```
