Much of this was inspired by [idiomatic-js](https://github.com/necolas/idiomatic-js). Please add to this guide if you find any particular patterns or styles that we've adopted internally. Submit a pull request to ask for feedback (if you're an employee).

## Table of Contents
1. [Naming](#naming)
1. [Marionette](#marionette)

## Naming
- Use the `js-` prefix for any `class` or `id` used as a JavaScript hook.
- Use the `qa-` prefix for `class` or `id` used as a testing hook.
- Do *NOT* apply styles to `js-` or `qa-` prefixed classes.

## Marionette
- Label `View`s with `className` exclusively, not `id`.
- Order view properties/methods as follows:
  1. View properties (alphabetically)
  1. Child view properties (alphabetically)
  1. Marionette methods (by lifecycle of the view)
  1. Custom methods (alphabetically)