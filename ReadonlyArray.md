# How-to

**Problem**

> How can I go from `ReadonlyNonEmptyArray<A>` to `Array<A>`?

**Solution**

```ts
import * as RA from 'fp-ts/ReadonlyArray'

const solution: <A>(as: ReadonlyArray<A>) => Array<A> = RA.toArray
```