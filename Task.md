# FAQ

> `Task` is a lazy promise that can't fail, any example of a promise that can't fail?

```ts
import * as T from 'fp-ts/Task'

const task: T.Task<void> = () =>
  new Promise((resolve) => setTimeout(resolve, 1000))
```