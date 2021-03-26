`postProcess` translates a transaction object from a simplified format to the full-featured format.

It expects the following fields:
- `type`: String, `'credit'` or `'debit'`
- `thisSide`: String, should uniquely identify an account
- `otherSide`: String, should uniquely identify an account
- `amount`: Number, the currency value in CAD

It expects other mandatory fields to have '$' prepended in the key; `$` is removed and values are passed through directly.
- `$time`: corresponds to the final property `time`
- `$title`: corresponds to the final property `title`
- `$tags`: corresponds to the final property `tags`

It expects custom properties to have `_` prepended in the key; `_` is removed and values are passed through directly.

Other fields – the ones that does not start with `$` or `_` – are considered intermediate fields and are discarded.