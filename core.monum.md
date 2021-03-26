Monum, money number, is a way to represent currency values. It can contain multiple currency values.

It supports add, subtract, and negate operations.

## API
#### `.isZero()` `.isNotZero()`
A monum `.isZero` iff all of its components are zero.

#### `isPositive()` `isNegative()`
Currency conversion inevitably occurs and thus it can be inaccurate when real value is near 0.

### Others
See test file for other APIs and example usage.