# Footgun 1

```ts
import { pipe } from 'fp-ts/function'

const doSomethingWithIndex = (n: number): number => n * 2

pipe(
  ['a', 'b', 'c'].findIndex((s) => s.length > 2), // no error
  doSomethingWithIndex,
  console.log
) // => -2, because findIndex returns -1 :facepalm: the type checker can't help us here

import * as RA from 'fp-ts/ReadonlyArray'

pipe(
  ['a', 'b', 'c'],
  RA.findIndex((s) => s.length > 2), // error
  doSomethingWithIndex,
  console.log
)
```

# Footgun 2

```ts
import { pipe } from '../src/function'

pipe(
  ['a', undefined, 'c'].find((s) => s === undefined || s === 'c'),
  console.log
) // undefined (<= what does it means? Did it found an element or not?)

import * as RA from 'fp-ts/ReadonlyArray'

pipe(
  ['a', undefined, 'c'],
  RA.findFirst((s) => s === undefined || s === 'c'),
  console.log
) // some(undefined) (<= found an element which is `undefined`)
```
