Indents: 4

Max line length: 100

## Typescript
See tslint config file [tslint.base.json](https://github.com/semanterra/yeanay-commons/blob/master/base/tslint.base.json).

### Commentary on quirks

For non-trivial functions, put **return value in a local variable `ret`**.  This is for readability and debugability.  It's always trivial to see the return value at a breakpoint.

**Prefer single return** (at end of function).  Not enforced.

**No semicolons.**  I've never had a bug because they aren't there; I very rarely write anything that would come close to having a problem.  Never continue a statement on a new line beginning with a parenthesis, and never break a `return` statement right after the `return`.

