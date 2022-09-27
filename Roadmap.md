# 3.0.0

- [x] make type class members `pipe`-ables
- [x] make all functions `pipe`-able
- [x] change HKT encoding
- [x] remove mutable modules (`Array`, `Map`, `NonEmptyArray`, `Record`, `Set`, `Tuple`)
- [x] switch to `readonly` arrays / tuples everywhere
- [X] change `ReadonlyNonEmptyArray` definition to `readonly [A, ...Array<A>]`
- [ ] drop CJS
- [ ] migration path (codemods?)

# 2.14.0

- [ ] migration path

**Renaming**

- [ ] `apFirst` -> `zipLeftPar`
- [ ] `apSecond` -> `zipRightPar`
- [ ] `mapLeft` -> `mapError`
- [ ] `bimap` -> `mapBoth`
- [ ] `chain*` -> `flatMap*`
- [ ] `chainFirst` -> `tap`
- [ ] `chainRec` -> `flatMapRec`
- [ ] `wilt` -> `partitionMapE`
- [ ] `wither` -> `filterMapE`
- [ ] `orElseFirst` -> `tapError`
- [ ] `Lazy` -> `LazyArg`
- [ ] `alt` -> `combineK`
- [ ] `zero` -> `emptyK`
- [ ] `concat` -> `combine`
- [ ] `apS` -> `bindPar`
- [ ] `Alt` -> `SemigroupK`
- [ ] `Alternative` -> `MonoidK`
- [ ] `Chain` -> `Flattenable`
- [ ] `ChainRec` -> `FlattenableRec`
- [ ] `Extend` -> `Extendable`
- [ ] `NaturalTransformation` -> `FunctionK`
- [ ] `Semigroupoid` -> `Composable`
- [ ] `Witherable` -> `FilterableWithEffect`

**Backporting**

- [ ] `FromOption` module
- [ ] add logging helpers (`log`, `logError`)
- [ ] add filter helpers
- [ ] `lift2` / `lift3`
