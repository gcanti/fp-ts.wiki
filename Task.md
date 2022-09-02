# FAQ

> `Task` is a lazy promise that can't fail, any example of a promise that can't fail?

```ts
import * as T from 'fp-ts/Task'

const task: T.Task<void> = () =>
  new Promise((resolve) => setTimeout(resolve, 1000))
```

> What's the difference between `ApplyPar` and `ApplySeq`

`ApplyPar` runs tasks in parallel, `ApplySeq` runs tasks sequentially