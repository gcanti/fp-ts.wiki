# FAQ

#### How can I go from `ReadonlyNonEmptyArray<A>` to `Array<A>`?

```ts
import * as RA from 'fp-ts/ReadonlyArray'

export const solution: <A>(as: ReadonlyArray<A>) => Array<A> = RA.toArray
```