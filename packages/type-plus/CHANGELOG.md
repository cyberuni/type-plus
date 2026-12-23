# type-plus

## 8.0.3

### Patch Changes

- 3930488: Correct the `nominalMatch` example in the readme: different names do not compile, and primitive values match at runtime.

## 8.0.2

### Patch Changes

- 5783e1f: Include `CHANGELOG.md` in the published package.

## 8.0.1

### Patch Changes

- ce050b0: Bring the readmes in line with 8.0.0.
  
  - The package readme states the Node.js floor (20.19 or 22.12), the ESM-only build, the `type-plus/testing` entry and the `Json*` renames, and drops the pre-release wording.
  - The `src/**/readme.md` pages correct examples whose results did not match the types, use `import type` for type-only names, and use the `$Never.$Options` names.

## 8.0.0

### Major Changes

- 9a2ff05: Ship ESM only. The CommonJS build in `cjs/` is gone, and so is the `require` export condition.
  
  Both builds were about 4.5 MB each, so every install, including transitive ones, carried a second copy of the runtime.
  `require('type-plus')` still works on Node.js 20.19 and later, and 22.12 and later, which load ES modules through `require()` without a flag.
  `engines.node` now declares that floor: `^20.19.0 || >=22.12.0`.
- 8c1d53f: Fix the JSON types and add `JsonCompatible`, `IsJson` and `IsNotJson`.
  
  - `JsonArray` is readonly, so readonly arrays, tuples and `as const` data are accepted as `JsonTypes`.
  - `JsonObject` rejects a property holding `undefined` (`{ a: undefined }`). An optional property (`{ a?: number }`) is still accepted. A read from it is `JsonTypes | undefined` under `noUncheckedIndexedAccess`, and `JsonTypes` without it.
  - Add `JsonCompatible<T>`: constrain with `T extends JsonCompatible<T>` to accept any JSON-safe value, including an `interface`, which TypeScript never lets satisfy `JsonTypes`. The compiler error names the path of the part that is not JSON, such as `"not JSON at $.profile.createdAt"`.
  - Add the `IsJson<T>` and `IsNotJson<T>` predicates, with the usual `selection`, `distributive` and branch options.
  - Remove `JsonTypes.get` and the `JsonTypes` and `JSONTypes` values. `type-plus` only ever exported them as types, so they were unreachable. The deprecated `JSONTypes` type alias stays until 9.0.
  
  Migration:
  - Replace `JsonTypes.get<T>(obj, 'a', 'b')` with a plain property read and a cast.
  - Replace a `T extends JsonTypes` constraint that has to accept interfaces with `T extends JsonCompatible<T>`.
- ae0797e: Let a later `stub.builder().with()` object win over an earlier initializer on the same key.
  
  Before, a later `.with()` object only filled in keys the earlier initializers left unset, so `stub.builder({ a: 1 }).with({ a: 5 }).create()()` returned `{ a: 1 }`. It now returns `{ a: 5 }`. Objects are deep-merged, so nested keys a later object does not set are kept.
  
  The partial stub passed to the created function still wins over every object initializer, and a function initializer still receives the stub so far and returns the next one.
  
  Migration:
  - If you relied on an earlier `.with()` value surviving a later one, reorder the `.with()` calls or drop the key from the later object.
- 6b19c44: Move `testType` and `stub` to the `type-plus/testing` entry. `type-plus` no longer exports them, so production code does not pay to parse them or see them in auto-import.
  
  Migration:
  - Replace `import { stub, testType } from 'type-plus'` with `import { stub, testType } from 'type-plus/testing'`.
  - Under `moduleResolution: "node"`, the `typesVersions` field resolves the types of `type-plus/testing`.
- 78c4ac8: Answer `any`, `unknown`, `never` and `void` with TypeScript's own assignability relation in
  `CanAssign`, `IsAssign`, `StrictCanAssign`, `Assignable` and `NotAssignable`.
  
  `CanAssign<A, B>` was a bare `A extends B` behind a `boolean` guard. `extends` is not
  assignability: it gets all three special types wrong, and `boolean extends A` swallowed `any`
  and `unknown` on the way past. The rule now applied everywhere is the compiler's:
  
  - `any` is assignable to every type except `never`, and every type is assignable to `any`.
    The relation is **symmetric** for `any`, exactly as it is in TypeScript — both
    `const b: number = a` and `const c: any = n` compile.
  - `unknown` is the top type: everything is assignable to it, and it is assignable only to
    `any` and `unknown`.
  - `never` is the bottom type: it is assignable to everything, and nothing but `never` is
    assignable to it.
  - `void` is not special to the relation and is answered structurally.
  - Unknown-like unions such as `{} | null | undefined`, which TypeScript relates to `unknown` in
    both directions, are compared structurally rather than answered as `unknown`.
  
  Before / after:
  
  ```ts
  type R = CanAssign<any, number> // was false,  now true    <- #349
  type R = CanAssign<never, any> // was never,  now true
  type R = CanAssign<never, number> // was never,  now true
  type R = CanAssign<never, unknown> // was never,  now true
  type R = CanAssign<never, never> // was never,  now true
  
  type R = StrictCanAssign<unknown, number> // was true,   now false
  type R = Assignable<unknown, 1> // was true,   now false
  type R = NotAssignable<unknown, 1> // was false,  now true
  
  type R = Assignable<1, void> // was true,   now false
  type R = Assignable<void, 1> // was true,   now false
  type R = NotAssignable<undefined, void> // was true,   now false
  ```
  
  `Assignable` and `NotAssignable` had no `$void` branch at all, so a `void` on either side fell
  through `$Special` to an unconditional `$then`. That is why the two of them, which are supposed to
  be complements, both answered `true` for `<1, void>` and both answered `true` for `<undefined, void>`.
  
  Unchanged: distribution over unions (`CanAssign<number | string, number>` is still `boolean`),
  the `boolean` special case (`CanAssign<boolean, false>` is still `false`), the `$any` / `$unknown`
  / `$never` branch overrides, and `Assignable.$` / `IsExtend`, which remain the raw
  `A extends B` forms for anyone who wants the unadorned behavior.
  
  Closes [#349](https://github.com/unional/type-plus/issues/349).
- a27e32e: Update `IsSymbol` and variances
- bee62fe: Make the branch markers named interfaces, and declare every predicate's `$Options` as an interface.
  
  `$Then`, `$Else`, `$Any`, `$Unknown`, `$Never`, `$NotNever` and `$Void` were string subtypes built
  on `$Type`. They are now interfaces extending `$Branch`, which carries the branch name in a
  namespaced string key:
  
  ```ts
  export interface $Branch<P extends `$${string}`> {
  	readonly '~type-plus/branch': P
  }
  export interface $Then extends $Branch<'$then'> {}
  ```
  
  `$Branch.$Key` names that key (`'~type-plus/branch'`), so type-level code can read a marker's
  name with `$B[$Branch.$Key]` without spelling the key out.
  
  Markers print by name in hovers and errors, are no longer strings, and stay distinct from each other:
  
  ```ts
  const a: $Then = 1
  // was: Type '1' is not assignable to type '$<"branch", "$then"> & "$then"'.
  // now: Type 'number' is not assignable to type '$Then'.
  
  type R = IsString<$Then> // was true, now false
  ```
  
  The `$Options` of each predicate (`IsObject.$Options`, `IsNever.$Options`, `Assignable.$Options`,
  and 60 more) is now an `interface … extends …` instead of an intersection alias. Expanding one
  now shows `$Options` instead of `$Selection.Options & … & $InputOptions<($<"branch", "$any"> & "$any") | …>`,
  and each use costs 2 to 4 fewer type instantiations.
  
  **Breaking** only for code that:
  
  - reads `_$value` (or `$Type.$ValueKey`) on a marker — read `$Branch.$Key` instead, or match
    the marker with `extends`;
  - relies on a marker being a string, such as `$Then extends string` or `$Then extends '$then'`.
  
  Refs [#689](https://github.com/cyberuni/type-plus/issues/689).
  Closes [#684](https://github.com/cyberuni/type-plus/issues/684).
- 3957e31: Update `IsUnknown` and `IsNotUnknown`. Remove `UnknownType` and `NotUnknownType`.
- 20f127c: Rename `$ExtractManipulatedString` to `ExtractManipulatedString`.
  
  A leading `$` marks the type-branching machinery (`$Then`, `$Else`, `$Selection`, `X.$Options`).
  `ExtractManipulatedString` is a string util that takes no part in it, so the prefix misled.
  The type is new in 8.0, so no stable release is affected.
  
  Migration: replace `$ExtractManipulatedString<T>` with `ExtractManipulatedString<T>`.
- 1069119: Remove the types and functions deprecated in v7.
  
  | Removed | Replacement |
  | --- | --- |
  | `First` | `FindFirst`, `ArrayPlus.Find` |
  | `isType.t()` | `isType()`, `testType.true()` |
  | `isType.f()` | `isType()`, `testType.false()` |
  | `isType.never()` | `isType()`, `testType.never()` |
  | `isType.equal()` | `testType.equal()` |
  | `CommonKeys` | `CommonPropKeys` |
  | `PadLeft` | `PadStart` |
  
  `isType()` itself is unchanged — only the `t`, `f`, `never` and `equal` members hanging off it are gone.
  
  Newly deprecated, to be removed in the next major:
  
  | Deprecated | Replacement |
  | --- | --- |
  | `Concat` | `ArrayPlus.Concat` |
  | `drop()` | none — the type does not sufficiently cover the use cases |
- abb9141: Stop exposing implementation helpers as public namespace members.
  
  157 helpers were reachable from the package entry, for example `IsNumber._D`, `IsBigint._SD`,
  `IsIntegerLiteral._L`, `IsNever._O`, `Pick._`, `Some._Fn`, `$Fn._Test`, `$StrictOptions._Message`,
  `ArrayPlus.IndexAt._`, `TuplePlus.Filter._Fn`, and every `X.$UtilOptions`.
  The undocumented `Some.Strict`, `Some.StrictArray`, `Some.StrictTuple`, `Some.Loose`, `Some.LooseArray`
  and `Some.LooseTuple` were public too.
  They are now unexported module-level types, so they no longer show up in autocomplete and can change
  without a breaking release. The public types they back behave the same.
  
  Migration:
  
  - `X._*` and `Some.Strict*`/`Some.Loose*`: use the public type (`IsNumber<T>`, `IsNumber.$<T, $O>`,
    `Some<A, C>`) instead.
  - `X.$UtilOptions`: spell out the options it stood for. For `Assignable` and `NotAssignable` that is
    `$Selection.Options & $Distributive.Options`; the predicates that take `exact` add `& $Exact.Options`.
  - `$StrictOptions._Message<K, A>`: read the message off the constraint,
    `$StrictOptions<{ [k in K]: unknown }, A>[K]`.
- f1fef6d: Merge `Equal` into `IsEqual<A, B, $O>`, move `IsLiteral` and `Some` onto `$Options`,
  and remove the last deprecated positional aliases (#707).
  
  **Behavior change: `IsEqual` no longer treats symbols as equal to each other.**
  The old `IsEqual` fell back to "both are symbols, so equal" whenever the structural check failed.
  It now uses `Equal`'s implementation, which has no such fallback:
  
  | | before | after |
  | --- | --- | --- |
  | `IsEqual<typeof s1, typeof s1>` | `true` | `true` |
  | `IsEqual<typeof s1, typeof s2>` (two distinct `unique symbol`s) | `true` | `false` |
  | `IsEqual<typeof s1, symbol>` | `true` | `false` |
  
  `testType.equal` routes through `IsEqual`, so an assertion such as
  `testType.equal<typeof s, symbol>(true)` now fails to compile and must become `(false)`.
  
  `IsEqual` and `IsNotEqual` take the `$Options` object in place of positional `Then`/`Else`,
  and gain `{ selection: 'filter' }`, `$Branch` and `$Fn`.
  `IsNotEqual<A, B, { selection: 'filter' }>` keeps `A` when it differs from `B`,
  which is the filter form #275 asked for.
  
  `Some`'s `Mode` moves into `$O` as `mode`, beside `selection` and the branch overrides.
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `Equal<A, B, $O>` | `IsEqual<A, B, $O>` |
  | `Equal.$Fn`, `Equal.$Branch`, `Equal.$Same`, ... | `IsEqual.$Fn`, `IsEqual.$Branch`, `IsEqual.$Same`, ... |
  | `IsEqual<A, B, Then, Else>` | `IsEqual<A, B, { $then: Then; $else: Else }>` |
  | `IsNotEqual<A, B, Then, Else>` | `IsNotEqual<A, B, { $then: Then; $else: Else }>` |
  | `NotEqual<A, B>` | `IsNotEqual<A, B>` |
  | `IsLiteral<T, Then, Else>` | `IsLiteral<T, { $then: Then; $else: Else }>` |
  | `Some<A, C, 'strict'>` | `Some<A, C, { mode: 'strict' }>` |
  | `Some<A, C, Mode, Then, Else>` | `Some<A, C, { mode: Mode; $then: Then; $else: Else }>` |
  | `CanAssign<A, B>`, `IsAssign<A, B>` | `Assignable<A, B>` |
  | `StrictCanAssign<A, B>` | `Assignable<A, B, { distributive: false }>` |
  | `Extendable<A, B>` | `Assignable.$<A, B, { selection: 'filter' }>` |
  | `NotExtendable<A, B>` | `NotAssignable.$<A, B, { selection: 'filter' }>` |
  | `IsExtend<A, B, Then, Else>` | `Assignable.$<A, B, { $then: Then; $else: Else }>` |
  | `IsNotExtend<A, B, Then, Else>` | `NotAssignable.$<A, B, { $then: Then; $else: Else }>` |
  
  `StringIncludes` and `NotUnknownOr` keep their positional parameters by design.
- 0523360: Remove `LooseArrayType`, `IsLooseArray`, `NotLooseArrayType` and `IsNotLooseArray`.
  
  These were a stopgap added while `ArrayType` still did a strict, tuple-excluding
  check (#330). `ArrayType` and its variances are gone in 8.0.0, and their
  replacement `IsArray` is loose by default — a tuple is an array, the same way a
  string literal is a `string` for `IsString`. That leaves the stopgap with nothing
  to stop.
  
  Migration:
  
  | Removed | Replacement |
  | --- | --- |
  | `LooseArrayType<T>` | `IsArray<T, { selection: 'filter' }>` |
  | `IsLooseArray<T>` | `IsArray<T>` |
  | `NotLooseArrayType<T>` | `IsNotArray<T, { selection: 'filter' }>` |
  | `IsNotLooseArray<T>` | `IsNotArray<T>` |
  
  The filter form is not a literal drop-in: `IsArray` distributes over unions, so
  `IsArray<number[] | 1, { selection: 'filter' }>` is `number[]`, where
  `LooseArrayType<number[] | 1>` returned the whole `number[] | 1`.
  
  For anyone who relied on the old strict `ArrayType` behaviour, that is
  `IsArray<T, { exact: true }>` (`{ selection: 'filter', exact: true }` to filter).
  
  `ArrayPlus.IsReadonly` is now built on `IsArray`; its behaviour is unchanged.
- 2a0d791: Rename `case*` to `$*` to make them easier to use.
- d677a79: Remove `StrictBigintType` and `NotStrictBigintType`
- 47222b5: Make the `ArrayPlus`, `MathPlus`, `NumericPlus`, `ObjectPlus`, `StringPlus`, `TuplePlus` and `Bit` namespaces show their TSDoc on hover.
  
  Six of them were `export * as X` re-exports of a module. TypeScript never attaches a doc comment to such a namespace, so hovering `ArrayPlus` showed nothing. All seven are now declared namespaces whose members alias the types they group. The members are the same types as before.
  
  **Breaking, for `verbatimModuleSyntax` only.** A declared namespace exists only at the type level, so the package no longer exports an (empty) runtime object for `ArrayPlus`, `MathPlus`, `NumericPlus`, `ObjectPlus` or `TuplePlus`. Under `verbatimModuleSyntax`, a value import of one now fails with TS1484. `StringPlus` and `Bit` already worked this way.
  
  Migration: import them as types.
  
  ```ts
  import type { ArrayPlus } from 'type-plus'
  // or
  import { type ArrayPlus, testType } from 'type-plus'
  ```
- 3fbd3dc: Honor `exact` on the numeric sign and integer predicates, and add the literal variants.
  
  `IsPositive`, `IsNegative`, `IsInteger`, `IsNotPositive`, `IsNotNegative` and `IsNotInteger`
  declared `exact` and never read it. The option compiled and did nothing. It now follows the string
  family, where `exact` separates the wide type from its literals: with `exact: true` only the wide
  `number` and `bigint` match, and every literal answers the `$else` branch. The sign of a wide type
  is unknown, so it stays `boolean`.
  
  ```ts
  type R = IsPositive<number, { exact: true }> // boolean
  type R = IsPositive<1, { exact: true }> // was true, now false
  type R = IsInteger<bigint, { exact: true }> // true
  type R = IsNotInteger<1, { exact: true }> // was false, now true
  ```
  
  The other half of the split is new: `IsPositiveLiteral`, `IsNegativeLiteral`, `IsIntegerLiteral`,
  `IsNotPositiveLiteral`, `IsNotNegativeLiteral` and `IsNotIntegerLiteral` match only literals, the
  way `IsNumberLiteral` does for `IsNumber`.
  
  ```ts
  type R = IsPositiveLiteral<1> // true
  type R = IsPositiveLiteral<1n> // true
  type R = IsPositiveLiteral<-1> // false
  type R = IsPositiveLiteral<number> // false
  type R = IsIntegerLiteral<1.1> // false
  ```
  
  They do not take `exact`. On strings `exact` excludes template literal types such as `${number}`;
  numbers have no equivalent middle case — a numeric enum member and a literal intersected with a
  record are both literals either way — so the option would compile and do nothing.
  
  For the same reason `exact` is **removed** from `IsNumberLiteral`, `IsNotNumberLiteral`,
  `IsBigintLiteral`, `IsNotBigintLiteral` and `IsNumeric`, none of which ever read it.
  
  **Breaking** for code that:
  
  - passes `{ exact: true }` to `IsPositive`, `IsNegative`, `IsInteger`, `IsNotPositive`,
    `IsNotNegative` or `IsNotInteger` — the option used to be ignored and now changes the answer.
    Drop it to keep the old result, or reach for the matching `*Literal` type;
  - passes `exact` to `IsNumberLiteral`, `IsNotNumberLiteral`, `IsBigintLiteral`,
    `IsNotBigintLiteral` or `IsNumeric` — with `$StrictOptions` that is now a compile error. Drop it;
    the result is unchanged.
  
  Calls that pass no `exact` answer exactly as before.
  
  Closes [#695](https://github.com/cyberuni/type-plus/issues/695).
- 3710c48: `ArrayPlus.IndexAt` now takes an options object instead of positional fallback type parameters.
  
  The three positional parameters `Fail`, `Upper`, and `Lower` are replaced by
  `Options`, which covers five cases:
  
  | Option | Applies when | Default |
  | --- | --- | --- |
  | `$never` | `A` is `never` | `never` |
  | `$array` | `A` is an array (not a tuple) | `N` |
  | `caseEmptyTuple` | `A` is `[]` | `never` |
  | `caseUpperBound` | `N` is past the upper bound | `A['length']` |
  | `caseLowerBound` | `N` is past the lower bound | `0` |
  
  The `$never` and `$array` cases are new: they were previously not customizable.
  Only the cases you specify are overridden; the rest keep their defaults.
  
  Migration:
  
  ```ts
  // before
  type R = IndexAt<[1], 1, 'f', 'u', 'l'>
  // after
  type R = IndexAt<[1], 1, { caseEmptyTuple: 'f'; caseUpperBound: 'u'; caseLowerBound: 'l' }>
  ```
  
  Note that the old `Fail` parameter also covered the `A is never` case.
  If you relied on that, set `$never` to the same type as `caseEmptyTuple`.
  
  Default behavior is unchanged, so `IndexAt<A, N>` and `ArrayPlus.At` /
  `ArrayPlus.IsIndexOutOfBound` are not affected.
- 3889802: Move `ArrayPlus.IsReadonly`, `IsEmptyObject`, `IsRecord` and `IsDisjoint` onto `$O` (#720).
  
  Each now takes `$O extends $StrictOptions<$O, X.$Options> = {}` and exports `$Options`, `$Default`,
  `$Branch` and `$Fn`, so it gains `$then`/`$else`, `{ selection: 'filter' }` and the `$Then`/`$Else`
  branch selectors. `IsDisjoint.$Fn<B>` fixes `B` and takes `A` as the input, like the other two-input
  predicates. The default call form of `IsEmptyObject`, `IsRecord` and `IsReadonly` gives the same result
  as before.
  
  **Breaking: `ArrayPlus.IsReadonly` drops its legacy options.**
  `IsReadonly.Options` and `IsReadonly.DefaultOptions` are replaced by `IsReadonly.$Options` and
  `IsReadonly.$Default`. The `$notArray` branch is removed: a value that is not an array now resolves to
  `$else`, and passing `$notArray` is a compile error. The `$never` branch stays, and `$any`, `$unknown`
  and `$void` are added.
  
  **Behavior change: `IsDisjoint` now always returns `true` or `false`.**
  It checks `keyof A & keyof B` for shared keys, which fixes two wrong results:
  
  | | before | after |
  | --- | --- | --- |
  | `IsDisjoint<{ a: 1; c: 1 }, { a: 1; b: 1 }>` (each side has a key the other lacks) | `boolean` | `false` |
  | `IsDisjoint<{ a: 1 }, {}>` | `never` | `true` |
  
  `ANotB`, `KeysWithDiffType`, `LeftJoin` and `Merge` only test `IsDisjoint<A, B> extends true`, so
  their results do not change.
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `IsReadonly<A, IsReadonly.Options>` | `IsReadonly<A, IsReadonly.$Options>` |
  | `IsReadonly.DefaultOptions` | `IsReadonly.$Default` |
  | `IsReadonly<A, { $notArray: X }>` | `IsArray<A, { $then: IsReadonly<A>; $else: X }>` |
  | `IsReadonly<A, { $then: T; $else: E; $notArray: E }>` | `IsReadonly<A, { $then: T; $else: E }>` |
- 30f35be: Remove `IsStrictFunction` and `IsNotStrictFunction`. Use `IsFunction<T, { exact: true }>` and `IsNotFunction<T, { exact: true }>` instead; they give the same result for every option.
  
  `IsFunction` and `IsNotFunction` now honor `exact`. With `{ exact: true }` they match only the type `Function` itself, not a function signature. Before, `IsFunction` accepted `exact` and ignored it, and `IsNotFunction` rejected it. `IsFunction<() => void, { exact: true }>` is now `false`; it was `true`.
  
  `testType.strictFunction` still works and is now built on `IsFunction` with `exact: true`. Passing `exact: false` to it does not loosen the check.
  
  Every predicate with `$Options` now exports a `$Default` that spells out the value each option takes when it is left out. `IsFalse`, `IsBoolean`, `IsBigintLiteral`, `IsObject` and 46 others gained one; `IsNotFunction.$Default` now includes `$Exact.Default`.
- d0a868b: The type predicates distribute over a union by default.
  
  A 7.x predicate checked a union as a whole, so a union with any member that failed answered `false`.
  A v8 predicate checks each member and combines the answers. A union whose members pass and fail now answers `boolean`:
  
  ```ts
  type R = IsString<'a' | 1> // 7.x: false, 8.0: boolean
  type R = IsTrue<boolean> // 7.x: false, 8.0: boolean
  type R = IsNotString<'a' | 1> // 7.x: true,  8.0: boolean
  ```
  
  The filter form keeps the members that pass. `IsString<'a' | 1, { selection: 'filter' }>` is `'a'`, where the 7.x `StringType<'a' | 1>` was `never`.
  
  This applies to `IsArray`, `IsBigint`, `IsBoolean`, `IsFalse`, `IsFunction`, `IsInteger`, `IsNull`, `IsNumber`, `IsNumeric`, `IsObject`, `IsString`, `IsSymbol`, `IsTrue`, `IsTuple`, `IsUndefined`, `IsVoid`, and the `IsNot*` negation of each.
  `IsPositive`, `IsNegative`, `IsNotPositive` and `IsNotNegative` already distributed in 7.x and do not change.
  
  A result tested with `extends true` behaves as before, because `boolean` does not extend `true`.
  A result tested with `extends false`, or compared with `IsEqual`, changes.
  
  Migration: pass `{ distributive: false }` to keep the 7.x result.
  
  ```ts
  type R = IsString<'a' | 1, { distributive: false }> // false
  type R = IsString<'a' | 1, { distributive: false; selection: 'filter' }> // never
  ```
  
  See [Predicates distribute over unions](https://cyberuni.github.io/type-plus/guides/migrating-to-v8/#predicates-distribute-over-unions) in the migration guide.
- 3ea3bb4: Remove the top-level `Partial`, `Required`, `Pick` and `Omit` (#740).
  
  **Breaking.** They shadowed the TypeScript built-ins of the same name while meaning something else,
  and were deprecated aliases of the `ObjectPlus` forms. Replace each one:
  
  | Removed | Replacement |
  | --- | --- |
  | `Partial<T>` | `ObjectPlus.Partial<T>` |
  | `Required<T>` | `ObjectPlus.Required<T>` |
  | `Pick<T, K>` | `ObjectPlus.Pick<T, K>` |
  | `Omit<T, K>` | `ObjectPlus.Omit<T, K>` |
  
  Import the namespace with `import type { ObjectPlus } from 'type-plus'`.
  
  Do not just delete the import: the file then compiles against the built-in, which differs in the
  cases the `ObjectPlus` TSDoc lists. `Required` also strips `undefined` from required properties,
  `Pick` and `Omit` distribute over a union `T`, and `Partial` adds `| undefined` under
  `exactOptionalPropertyTypes`.
- a0dfb87: Remove the deprecated exports before 8.0 GA (#722).
  
  **Breaking.** Each name below is gone from the package. Replace it as shown:
  
  | Removed | Replacement |
  | --- | --- |
  | `Concat<A, B>`, `ArrayPlus.Concat<A, B>` | the spread tuple `[...A, ...B]` |
  | `KeepMatch<A, C>` | `Filter<A, C>` |
  | `MapToProp<A, P>` | `IntersectOfProps<A, P>` |
  | `PropUnion<A, P>` | `UnionOfProps<A, P>` |
  | `PartialExcept<T, U>` | `PartialOmit<T, U>` |
  | `Except<T, K>` | `ObjectPlus.Omit<T, K>` |
  | `KeysOfOptional<T>` | `OptionalKeys<T>` for the optional keys, `keyof T` for the key union |
  | `PromiseValue<P>` | the built-in `Awaited<P>` |
  | `EitherAnd<A, B, C, D>` | `EitherOrBoth<A, B, C, D>` |
  | `NoInfer<T>` | TypeScript's built-in `NoInfer<T>` (TS 5.4+) |
  | `Failed<Msg>`, `FailedT<Msg, T>` | `$Error<Msg>` |
  | `B` namespace | `Bit` (`B.And` → `Bit.And`) |
  | `NumberPlus` namespace | `NumericPlus`, plus the top-level `IsNumber` and `IsNotNumber` |
  | `reduceKey()` | `reduceByKey()` |
  | `unpartial()` | import `unpartial` from the `unpartial` package |
  | `assertType()` and its members | `testType` for type-level checks, `x satisfies T` for compile-time assignability, `isType()` or a type guard for runtime narrowing |
  | `isConstructor()` | none; it passed any function callable with `new` |
  | `drop()` | none; the `DropMatch` type stays |
  
  `testType.Failed` is a different type and stays.
  
  `required()` and `requiredDeep()`, also re-exported from the `unpartial` package, stay. They now have
  TSDoc and a spec: `required()` merges shallowly and lets a later `undefined` overwrite, while
  `requiredDeep()` merges nested objects and keeps the earlier value over a later `undefined`.
- dce951c: Remove `canAssign()` and the one-argument `isType<T>(v)`. Neither checked anything at runtime.
  `testType` is the testing API for types; in code, use `satisfies`.
  
  | Removed | In a test | In code |
  | --- | --- | --- |
  | `canAssign<T>()(v)` | `testType.canAssign<typeof v, T>(true)` | `v satisfies T` |
  | `canAssign<T>(false)(v)` | `testType.canAssign<typeof v, T>(false)` | |
  | `isType<T>(v)` | `testType.canAssign<typeof v, T>(true)` | `v satisfies T` |
  
  `isType(subject, validator)` is a runtime type guard and stays.
- d6216bd: Remove `$SelectInvert` and `$SelectInvertStrict`, and export `$Void`.
  
  `$SelectInvert` and `$SelectInvertStrict` were an older generation of the options convention.
  `IsNotNumeric`, `IsNotFunction` and `IsNotStrictFunction` now build on `$Special` and
  `NotAssignable.$`, like the other `IsNot*` predicates. Their results do not change.
  `IsNotNumeric.$` and `IsNotFunction.$` are new type utils that skip the special-type checks.
  `IsNotNumeric.$Branch` and `IsNotFunction.$Branch` now take an optional `$O`, like their siblings.
  
  **Breaking** only for code that imports `$SelectInvert` or `$SelectInvertStrict`.
  Use `NotAssignable.$` inside `$Special` instead, as `IsNotNumeric` does.
  
  `$Void` is now exported. It already appeared in public constraints such as `IsObject.$Options`,
  but consumers could not name it.
  
  The docs now agree with the code on the default: `$O` defaults to `{}`, so a plain call such as
  `IsObject<T>` returns `true` or `false`. Pass `X.$Branch` when you compose predicates. The
  `$Selection` docs no longer call `$Branch` the recommended default. Examples that used the removed
  `$SelectionBranch` and `$SelectionPredicate` names now use `X.$Branch` and `$Selection.Branch`.
  `IsAnyOrNever` now defaults `$O` to `{}` like the other predicates, instead of
  `$Selection.Predicate`. Plain calls return the same `true`/`false`. The change also fixes
  `{ selection: 'filter' }`: `IsAnyOrNever<never, { selection: 'filter' }>` now returns `never`.
  Its examples now show the real `true`/`false` results.
  
  Closes [#688](https://github.com/cyberuni/type-plus/issues/688).
- 9e51d0b: Remove `NonUndefined`. Use `Exclude` instead.
  Remove `NonNull`. Use `Exclude` instead.
- 0616400: Update and release as ESM package only.
- fa3708a: Reject unknown option keys.
  
  Every type that takes an options parameter `$O` now constrains it with `$StrictOptions<$O, X.$Options>`.
  A misspelled key used to compile whenever a valid key sat next to it. It is now an error that names the key and, for a prefix match, suggests the valid one:
  
  ```ts
  type R = IsObject<{}, { distributive: false; exactt: true }>
  // Type 'true' is not assignable to type '"'exactt' is not a valid option. Did you mean 'exact'?"'.
  
  type R = IsNever<1, { distributive: false; $else: 'E' }>
  // Type 'false' is not assignable to type '"'distributive' is not a valid option"'.
  ```
  
  `IsNever`, `IsNotNever`, `IsUnknown`, `IsNotUnknown`, `IsNotFunction`, `IsNotNumeric` and `IsNotStrictFunction` already resolved a `$void` branch,
  but their `$Options` did not declare it. They declare `$void` now, so `IsNever<void, { $void: 'V' }>` stays accepted and answers `'V'`.
  
  `testType` rejects unknown keys the same way.
  
  New exports:
  
  - `$StrictOptions<$O, A>`: the constraint, for your own types.
  - `$ForwardOptions<$O, A, K>`: narrows a generic wrapper's `$O` to the keys `A` accepts, so the wrapper can pass it on.
  - `$ErrorMessage<M>`: the message string type the constraint reports through.
  
  **Breaking** for a generic type that passes its own `$O` to a type-plus type:
  
  ```ts
  type Mine<T, $O extends IsObject.$Options = {}> = IsObject<T, $O>
  // error TS2344: Type '$O' does not satisfy the constraint '$StrictOptions<$O, $Options>'.
  ```
  
  Repeat the strict constraint when your type takes the same options,
  or forward through `$ForwardOptions` when it takes its own:
  
  ```ts
  type Mine<T, $O extends $StrictOptions<$O, IsObject.$Options> = {}> = IsObject<T, $O>
  
  type Yours<T, $O extends $StrictOptions<$O, Yours.$Options> = {}> =
  	IsObject<T, $ForwardOptions<$O, IsObject.$Options>>
  ```
  
  Do not narrow with `$O extends $StrictOptions<$O, IsObject.$Options> ? IsObject<T, $O> : never` in a type with options of its own:
  it answers `never` whenever one of those options is passed.
  
  The constraint costs about 3 type instantiations per use without options and about 15 with options.
  See the [migration guide](https://cyberuni.github.io/type-plus/guides/strict-options/).
  
  Refs [#689](https://github.com/cyberuni/type-plus/issues/689).
  Closes [#685](https://github.com/cyberuni/type-plus/issues/685).
- 25b5d31: Remove `Positive`, `Negative`, `NumericType`, `NotNumericType`,
- 39b0941: Move the last positional `Then`/`Else` types onto the `$Options` object (#665).
  
  `If`, `HasKey`, `IsOptionalKey`, `IsUnion`, `ArrayPlus.IsIndexOutOfBound` and
  `StringPlus.Includes` were the remaining branching types taking their two
  outcomes as positional type parameters. They now take `$O`, like the rest of
  the `IsXXX` family, which also gives them `{ selection: 'filter' }` and the
  `$Branch` selectors for free.
  
  Following #661, the positional parameters are replaced in place rather than
  kept alongside the options object: position 3 cannot hold either a `Then` or an
  options object without guessing which one a caller meant.
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `If<Condition, Then, Else>` | `If<Condition, { $then: Then; $else: Else }>` |
  | `HasKey<T, K, Then, Else>` | `HasKey<T, K, { $then: Then; $else: Else }>` |
  | `IsOptionalKey<T, K, Then, Else>` | `IsOptionalKey<T, K, { $then: Then; $else: Else }>` |
  | `IsUnion<T, Then, Else>` | `IsUnion<T, { $then: Then; $else: Else }>` |
  | `UnionType<T>` | `IsUnion<T, { selection: 'filter' }>` |
  | `UnionType<T, Then, Else>` | `IsUnion<T, { $then: Then; $else: Else }>` |
  | `IsIndexOutOfBound<A, N, Then, Else>` | `IsIndexOutOfBound<A, N, { $then: Then; $else: Else }>` |
  | `StringPlus.Includes<S, Search, Then, Else>` | `StringPlus.Includes<S, Search, { $then: Then; $else: Else }>` |
  
  `UnionType` is removed rather than migrated. It defaulted to
  `Then = T, Else = never`, which is filter semantics, and `$O` spells that
  natively — so the `UnionType` / `IsUnion` pair collapses into one type plus an
  option, the same collapse #659 applied to the `LooseArrayType` family.
  
  The default call form of every type is unchanged: `IsUnion<T>` is still
  `true`/`false`, `IsIndexOutOfBound<A, N>` is still `true`/`false`.
  
  The filter subject is the value being checked, which for the two key
  predicates is the key rather than the record. That makes the filter form a key
  selection: `IsOptionalKey<T, keyof T, { selection: 'filter' }>` is
  `OptionalKeys<T>`.
  
  `StringIncludes` keeps its positional `Then`/`Else`. It is the low-level string
  check that `StringPlus.Includes` is built on, and was not part of #665's sweep.
- 7e2ab39: Update `IsTuple` and variances.
- 322a33d: Update `IsString` and its variances.
- c130e2e: Give the transforms the options convention the predicates use.
  
  Every transform that took options or a positional fallback now takes one last type parameter
  `$O extends $StrictOptions<$O, X.$Options> = {}`.
  Its namespace declares the keys in `X.$Options` and their defaults in `X.$Default`,
  and an unknown key is an error that names the key.
  A `$`-prefixed key names what the type returns in one case.
  The convention is written up in the [Options reference](https://cyberuni.github.io/type-plus/reference/options/).
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `Head<T, { caseEmptyTuple: X }>`, same for `Last`, `DropFirst`, `DropLast` | `Head<T, { $emptyTuple: X }>` |
  | `IndexAt<A, N, { caseEmptyTuple, caseUpperBound, caseLowerBound }>` | `IndexAt<A, N, { $emptyTuple, $upperBound, $lowerBound }>` |
  | `Add<A, B, Fail>`, and the same third parameter on `Subtract`, `Multiply`, `GreaterThan`, `Max` | `Add<A, B, { $fail: Fail }>` |
  | `Abs<N, Fail>`, `StringToNumber<S, Fail>`, `StringToBigint<S, Fail>`, `StringToNumeric<S, Fail>` | `Abs<N, { $fail: Fail }>` |
  | `At<A, N, Fail>`, `ArrayPlus.At<A, N, Fail>` | `At<A, N, { $fail: Fail }>` |
  | `CreateTuple<L, T, Fail>` | `CreateTuple<L, T, { $fail: Fail }>` |
  | `Exclude<T, U, R>` | `Exclude<T, U, { $excluded: R }>` |
  | `NotUnknownOr<T, Else>` | `NotUnknownOr<T, { $unknown: Else }>` |
  | `ObjectPlus.Merge<A, B, Options>` | `ObjectPlus.Merge<A, B>`; the parameter was never honored |
  | `TypePlusOptions.NotArray` | removed; declare `$notArray?: unknown` on your own `$Options` |
  | `X.Options`, `X.DefaultOptions` on `Head`, `Last`, `FindFirst`, `DropFirst`, `DropLast`, `CommonPropKeys` (top-level, `ArrayPlus`, `TuplePlus`), `Box`, `ArrayPlus.Find`, `ArrayPlus.Filter`, `ArrayPlus.IndexAt`, `ArrayPlus.ElementMatch`, `TuplePlus.Find` | `X.$Options`, `X.$Default` |
  
  The `$never`, `$array`, `$tuple`, `$notArray`, `$notBoxable`, `$notMatch`, `$widen`, `$unionNotMatch` and `widen` keys keep their names.
  
  `StringIncludes` keeps its positional `Then` and `Else`; `StringPlus.Includes` is the one with options.
  
  Two fixes ride along:
  the top-level `CommonPropKeys` now honors `$never` for an array input, and
  `StringToNumber` passes `$fail` through when it strips trailing zeros.
  
  A new `$Fail` namespace (`$Fail.$Options`, `$Fail.$Default`) gives a custom transform the `$fail` key.

### Minor Changes

- a8f999f: Add `Serialized` and `Deserialized`, which carry a value's type through a string so a two-line wrapper gives `JSON` or flatted a typed round trip.
  
  `Serialized<T, { circular: true }>` tags a format that keeps circular references, such as flatted's, and does not mix with plain JSON either way.
- 83b78ad: Add `ArrayPlus.Join`, the type-level `Array.prototype.join`. It joins a tuple into a string and is the inverse of `StringPlus.Split`.
  
  ```ts
  type R = ArrayPlus.Join<['a', 'b', 'c']> // 'a,b,c'
  type R = ArrayPlus.Join<['a', 'b', 'c'], '/'> // 'a/b/c'
  ```
- 5a7f0b6: Add `assertType(subject, validator, message?)`, the throwing counterpart of `isType()` for pre- and post-conditions.
  It throws a `TypeError` unless `validator` passes, and narrows `subject` to `T` after the call.
  
  ```ts
  assertType<string>(value, (v) => typeof v === 'string', 'value must be a string')
  value // string
  ```
  
  The validator is required. Unlike the `assertType` removed earlier in 8.0, it has no no-validator overload and no `isX` members.
- e707593: Add `ObjectPlus.Partial`, `ObjectPlus.Required`, `ObjectPlus.Pick` and `ObjectPlus.Omit`, which replace
  the top-level `Partial`, `Required`, `Pick` and `Omit` (#719). The top-level names are removed in 8.0.0
  (#740).
  
  The top-level names shadow the TypeScript built-ins of the same name, but they mean something else.
  An editor's auto-import can bring one in, and from then on every use of that name in the file
  switches meaning without an error:
  
  - `Required` also strips `undefined` from properties that were already required:
    `{ b: string | undefined }` becomes `{ b: string }`. The built-in only removes the `?`.
  - `Pick` and `Omit` distribute over a union `T` and accept the keys of any member. The built-ins work
    on the keys every member shares, so `Omit<{ k: 'x'; x: 1 } | { k: 'y'; y: 2 }, 'k'>` is
    `{ x: 1 } | { y: 2 }` here and `{}` with the built-in.
  - `Partial` adds `| undefined` to each property. It differs from the built-in only under
    `exactOptionalPropertyTypes`.
  
  In the `ObjectPlus` namespace they no longer shadow anything. Each type's TSDoc names its
  difference from the built-in.
  
  `Exclude` keeps its top-level name. With two arguments it is identical to the built-in, so shadowing
  it changes nothing; `$O['$excluded']` only adds behavior.
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `import type { Pick } from 'type-plus'` | `import type { ObjectPlus } from 'type-plus'`, then `ObjectPlus.Pick<T, K>` |
  | `Omit<T, K>` from `type-plus` | `ObjectPlus.Omit<T, K>` |
  | `Partial<T>` from `type-plus` | `ObjectPlus.Partial<T>` |
  | `Required<T>` from `type-plus` | `ObjectPlus.Required<T>` |
  
  Do not just delete the import: the file then compiles against the built-in, which gives different
  results in the cases above.
- 2a0189e: Add `Divide`, `A / B` on `number` and `bigint` literals, also available as `MathPlus.Divide`.
  
  A result that does not terminate is truncated toward zero to `precision` fractional digits, 16 by default: `Divide<1, 3>` is `0.3333333333333333`, the same literal as the runtime `1 / 3`.
  Set another precision with `Divide<2, 3, { precision: 2 }>` (`0.66`).
  When either input is a `bigint`, `Divide` is `Quotient`, since a `bigint` has no fractional values: `Divide<7n, 2n>` is `3n`.
  A zero divisor resolves to `$fail` (`never` by default), as in `Quotient`.
- 335b870: Rename `$ExactOptions` to `$Exact.Options`,
  `$ExactDefault` to `$Exact.Default`,
  `$IsExact` to `$Exact.Parse`
- 4b2b89c: Replace `Equal` with the new `$Equal` type.
- d418300: Rename `$IsDistributive` to `$Distributive.Parse`.
- 1ce1275: Accept a type function (`$Fn`) as the criteria of `FindLast` (and `ArrayPlus.FindLast`), as `FindFirst` and `Find` already do.
  
  With a type function, a union entry is matched one member at a time, and for an array the matching element types come back with `| undefined`:
  
  ```ts
  type R = FindLast<[1, 'x', { a: 1 }, 2], IsObject.$Fn> // { a: 1 }
  type R = FindLast<Array<1 | { a: 1 }>, IsObject.$Fn> // { a: 1 } | undefined
  ```
  
  This gives `FindLast` the strict mode that every other type taking a `Criteria` now has through `Equal.$Fn<X>`, which matches an entry exactly and does not widen (#298):
  
  ```ts
  type R = FindLast<[1, 2, 3], number> // 3
  type R = FindLast<[1, 2, 3], Equal.$Fn<number>> // never
  ```
- 1debfc2: `$Equality` to `$Equal`.
- 407b3d3: Deprecate `NoInfer`.
- 3dc7533: Add `IsNotAnyOrNever`, the negation of `IsAnyOrNever` (#749):
  
  ```ts
  type R = IsNotAnyOrNever<any> // false
  type R = IsNotAnyOrNever<never> // false
  type R = IsNotAnyOrNever<1> // true
  ```
- 3d70869: Remove `$Override`. It is not needed.
- abdc5fe: Update bit types
- 02b7ab7: Rename `JSONTypes`, `JSONPrimitive`, `JSONObject` and `JSONArray` to `JsonTypes`, `JsonPrimitive`, `JsonObject` and `JsonArray`.
  
  `type-plus` title-cases acronyms (`IsBigint`, `StringToBigint`), and the JSON types were the exception.
  The old names remain as deprecated aliases of the same types and will be removed in 9.0.
  
  Migration: replace `JSONTypes` with `JsonTypes`, and so on for the other three.
- 53f6c0b: Consolidate `$Selection` types.
- 1c7bab7: Deprecate `Failed` and `FailedT`.
- 33c0208: Update `IsFunction`, `IsNotFunction`, `IsStrictFunction`, `IsNotStrictFunction`.
  
  Remove `FunctionType`, `NotFunctionType`, `StrictFunctionType`, `NotStrictFunctionType`.
- f982121: Update to require typescript 5.4.
- afac18a: Add `IsStrictObject<T>` type.
- f4939f9: Add `testType.defer` and `testType.assert` for deferred type testing.
  
  A `testType.*` check asserts immediately: the expectation is an argument, so
  the failure is reported where the check is written. That makes a check
  impossible to extract into a reusable helper — the helper body is checked once,
  against type parameters that are not yet resolved, so nothing there can pass or
  fail.
  
  `testType.defer.*` takes no argument and returns the result as a type instead.
  A helper returns the results it collected, and `testType.assert()` checks them
  at the call site, where the type parameters are resolved:
  
  ```ts
  function testMyType<T>() {
  	return [testType.defer.string<T>(), testType.defer.not.never<T>()]
  }
  
  it('blah', () => { testType.assert(testMyType<'a'>()) }) // passes
  it('bruh', () => { testType.assert(testMyType<1>()) })   // fails here
  ```
  
  `testType.assert()` accepts results in any shape a helper returns — a single
  result, an array, an object, or any nesting of those. `testType.defer.not.*` is
  the deferred form of passing `false`. Deferred checks take the same options as
  their immediate counterparts, in the same position and merged over the same
  defaults. Every check has a deferred form except `inspect`, which is a
  development aid rather than a check.
  
  A failing check resolves to `testType.Failed<Check, Actual, Expected>` rather
  than a bare `false`, so the compiler error names the check that failed and the
  types it compared.
- f52a747: Add `LessThan`, `GreaterThanOrEqual`, `LessThanOrEqual` and `Min`, and the matching `MathPlus` members.
  
  They compare `number` literals and share the limits of `GreaterThan`: `bigint`, the wide `number`, and a fractional pair whose difference is a whole number resolve to `$fail` (`never` by default).
  `GreaterThanOrEqual` and `LessThanOrEqual` return that `$fail` value as is, not negated, and are `true` for two identical `number` literals, including fractional ones such as `GreaterThanOrEqual<1.5, 1.5>`.
  
  There is no `MathPlus.ToPositive`: `Abs` is that type.
- 2ed6063: Update `$Type` to work with primitive types and improve object type usage.
- af5a29a: Tidy the namespace surface. Nothing is removed; the losing names are deprecated and will go in a
  later major.
  
  - `Bit` is the one name for the bit namespace. `B` is deprecated: it is the name type parameters are
    most often given (`And<A, B>`), so a type parameter `B` shadows the namespace inside any generic that
    declares one. Replace `B.And` with `Bit.And`.
  - `NumberPlus` is deprecated in favor of `NumericPlus`. It held the same members plus `IsNumber` and
    `IsNotNumber`, which are on the top level. Replace `NumberPlus.IsInteger` with
    `NumericPlus.IsInteger`, and `NumberPlus.IsNumber` with `IsNumber`.
  - `MathPlus` now holds every math type: `Abs`, `GreaterThan` and `Max` join `Add`, `Decrement`,
    `Increment`, `Multiply`, `Subtract` and `ToNegative`.
  - `KeepMatch`, `PropUnion` and `MapToProp` are deprecated. Use `Filter`, `UnionOfProps` and
    `IntersectOfProps`, the same types under their primary names.
  - The `ArrayPlus` and `TuplePlus` TSDoc now lists what each namespace exports.
- 9e7d076: Add the missing negations of the predicates:
  `IsNotUnion`, `IsNotLiteral`, `IsNotOptionalKey`, `IsNotEmptyObject`, `IsNotRecord`,
  `HasNoKey`, `HasNoNull`, `HasNoUndefined` and `HasNoVoid`.
  
  Each one inverts its positive form, keeps the same rules, and has the same `$Options`, `$Default`, `$Branch` and `.$Fn` surface
  (`IsNotLiteral` has no `.$Fn`, because `IsLiteral` has none).
  The filter form keeps the input that fails the positive check:
  
  ```ts
  type R = IsNotUnion<number, { selection: 'filter' }> // number
  type R = HasNoNull<1 | 2, { selection: 'filter' }> // 1 | 2
  type R = HasNoKey<{ a: 1; b: 2 }, 'a' | 'c', { selection: 'filter' }> // 'c'
  ```
  
  For a predicate without a counterpart, such as `IsDisjoint`, negate its type function with `$Fn.Not`.
  
  This change is not breaking: it only adds exports.
- b98ed6d: Accept `readonly` for array.
  Add `ArrayPlus.IsReadonly`.
  
  Fix `ArrayPlus.Reverse` to support `readonly`.
- 19663d7: Rename `$SpecialType` to `$Special`.
- f09ef4d: Add `$Void` support.
- 5f1ff23: Deprecate `NotExtendable`, `IsExtend` and `IsNotExtend`, completing the group
  `Extendable` already belonged to. Nothing is removed and no behavior changes;
  each type now names its replacement.
  
  | Deprecated | Use instead |
  | --- | --- |
  | `IsExtend<A, B, Then, Else>` | `Assignable.$<A, B, { $then: Then; $else: Else }>` |
  | `IsNotExtend<A, B, Then, Else>` | `NotAssignable.$<A, B, { $then: Then; $else: Else }>` |
  | `Extendable<A, B>` | `Assignable.$<A, B, { selection: 'filter' }>` |
  | `NotExtendable<A, B>` | `NotAssignable.$<A, B, { selection: 'filter' }>` |
  
  `#665` names the replacement as `$Assignable`, which does not exist. The `$`
  type util hanging off `Assignable` and `NotAssignable` is the equivalent, and
  the mapping above is pinned by compiled assertions in
  `src/predicates/predicates_docs.spec.ts` rather than asserted.
  
  ⚠️ Migrating to plain `Assignable`/`NotAssignable` instead of the `$` member is
  **not** a rename. The plain types special-case `any`, `never` and `unknown`, so
  three inputs change answer:
  
  ```ts
  IsExtend<any, number> // boolean
  Assignable<any, number> // true
  Assignable.$<any, number, {}> // boolean -- the equivalent
  ```
  
  `Assignable.$` also requires its options argument explicitly (`{}` at minimum),
  and supports `{ distributive: false }`, which the deprecated four cannot
  express.
- 23ecd4a: Support TypeScript 5.4 and up.
  
  The `typescript` peer range widens from `>= 5.6.0` to `>= 5.4.0`. Nothing in
  the published types ever required 5.6 — the range was simply narrower than
  what the compiler matrix tested. `verify:dts` now type-checks the emitted
  `esm/index.d.ts` with 5.4, 5.5, 5.6 and 6.0, so the range is checked rather
  than asserted.
  
  The package is also now built with TypeScript 7 — one build, as before.
  Emitted JavaScript is unchanged; the declarations differ only in how the
  compiler renders them.
- cf966e7: Add `.$Fn` to every one-input predicate, so each of them can be passed to `Filter`, `Find`, `Some` and `DropMatch`.
  
  The special-type, primitive, numeric and structure predicates (`IsAny` … `IsUnion`), `HasNull`, `HasUndefined`, `HasVoid`, and every `IsNot…` counterpart, including `IsNotObject`, now expose `.$Fn<$O>`, the same shape as `IsObject.$Fn`:
  
  ```ts
  type R = TuplePlus.Filter<[1, 'a', 2.5], IsInteger.$Fn> // [1]
  type R = $Fn.Apply<IsNotString.$Fn, 1> // true
  ```
  
  Prefer `IsNotX.$Fn` over `$Fn.Not<IsX.$Fn>`: it costs about 110 fewer instantiations per `Filter` call on a 10-entry tuple (TypeScript 6.0).
- 75a74e0: Add `If.$Fn` and `ArrayPlus.IsIndexOutOfBound.$Fn`, so both can be passed to `Filter`, `Find`, `Some` and `DropMatch`.
  
  `If.$Fn` sends an input that is not a `boolean` to `$else`.
  `ArrayPlus.IsIndexOutOfBound.$Fn<A>` fixes the array and takes the index as its input; an input that is not a `number` goes to `$else`.
- 2d4d9b4: Reintroduce CJS support.
- fe284e2: Add `Quotient` and `Remainder`, integer division on `number` and `bigint` literals, also available as `MathPlus.Quotient` and `MathPlus.Remainder`.
  
  `Quotient<-7, 2>` is `-3`: it truncates toward zero, as `bigint` division does at runtime.
  `Remainder<-7, 2>` is `-1`: it takes the sign of the dividend, as `%` does.
  A fractional input or a zero divisor resolves to `$fail` (`never` by default).
- 69c5409: Add `Merge<A, B>` and `ObjectPlus.Merge<A, B>`
- df9c7fc: Align `RequiredPick` and `RequiredExcept` with `PartialPick` and `PartialOmit` (#739).
  
  - Add `RequiredOmit<T, U>`, and deprecate `RequiredExcept<T, U>` as an alias of it. `Omit` names the
    complement, as in `PartialOmit`.
  - `RequiredPick` and `RequiredOmit` now constrain `U` to `UnionKeys<T>` instead of `keyof T`, so `U`
    may name a key of any member of a union `T`.
  - Both now distribute over a union `T`. This changes the result for a union input:
  
    ```ts
    type U = { k: 'x'; a?: 1 } | { k: 'y'; a?: 2; b?: 3 }
  
    type R = RequiredPick<U, 'a'>
    // before: { a: 1 | 2 } & { k: 'x' | 'y' }
    // after:  ({ k: 'x' } & { a: 1 }) | ({ k: 'y'; b?: 3 } & { a: 2 })
    ```
  
    For a non-union `T`, the result has the same properties as before.
- d5e732a: Update `Equal` signature and implementation.
  Deprecate `IsEqual` and `IsNotEqual` in favor of `Equal`.
- 9c1ae45: Add `$Options`, `$Default` and `$Branch` to `HasNull`, `HasUndefined`, `HasVoid` and `IsAnyOrNever`, like the other predicates.
  
  Their option errors now name `$Options`, as every other predicate's do, instead of `Options`. `HasNull.$Branch`, which the `HasNull` docs already used, now exists.
- 5263e8f: Rename `$DistributiveOptions` to `$Distributive.Options` and `$DistributiveDefault` to `$Distributive.Default`.
- 17bf492: Remove `$Exact` namespace.
  `$Exact.$Options` is now `$ExactOptions`.
  `$Exact.$Default` is now `$ExactDefault`.
  `$Exact.$IsExact` is now `$IsExact`.
- 4c991f1: Add `Assignable<A, B>`.
  Deprecated `CanAssign<A, B>` and `StrictCanAssign<A, B>`.
- 51a7bea: Rename `$Select` to `$Equal`.
  Remove `$SelectStrict`, use `$Equal<T, U, { exact: true }>` instead.
- de54957: Add customize support for `ArrayPlus.Filter`
- b150471: Updato logical types.
- ed723c7: Add `$Void` support to `IsAny` and `IsNotAny`.
- e7ad7e3: Add `Slice<A, Start, End>`, also available as `ArrayPlus.Slice`: the type level `Array.prototype.slice()`.
  
  It gets the section of an array or tuple from `Start` up to, but not including, `End`, with negative indices and out-of-bound clamping as `slice()` does: `Slice<[1, 2, 3], -2>` is `[2, 3]`.
- 92fb5ad: Add `testType.has*` for asserting union membership.
  
  `testType.undefined<T>()` asks whether `T` *is* `undefined`. There was no way
  to ask whether `T` *contains* `undefined`, which is the common shape when a
  value is optional:
  
  ```ts
  type R = number | undefined
  
  testType.hasUndefined<R>(true)
  ```
  
  Three assertions are added — `hasUndefined`, `hasNull` and `hasVoid` — backed
  by the `HasUndefined`, `HasNull` and `HasVoid` predicates. `HasUndefined`
  already existed; `HasNull` and `HasVoid` are new and are exported alongside it.
  
  All three distribute over the union explicitly, checking each branch on its
  own before folding the branches back into a single answer. `HasUndefined`
  keeps the results it had; the explicit distribution matters for `HasVoid`,
  because `IsVoid<number | undefined>` widens to `boolean` and would otherwise
  report `number | undefined` as containing `void`.
  
  The `has*` methods take no options type parameter, alongside `any`, `unknown`,
  `never` and `equal`: `distributive` is what the check is made of, and none of
  `undefined`, `null` or `void` has a literal subtype for `exact` to narrow. Note
  that `has*` is not the same as passing `{ distributive: true }` to the plain
  check — distribution widens the result to `boolean`, which accepts both `true`
  and `false` and so asserts nothing, while `has*` folds the branches back into a
  single answer.
  
  Each also has a deferred form — `testType.defer.hasUndefined<T>()` and
  `testType.defer.not.hasNull<T>()` — keeping the rule that every `testType`
  check but `inspect` mirrors into `testType.defer`.
  
  There is no `hasAny`, `hasUnknown` or `hasNever`. A union absorbs those types,
  so they can never be one branch among several, and `testType.any`,
  `testType.unknown` and `testType.never` already answer the question.
- 7051adc: Add the type-level forms of more `String.prototype` methods to `StringPlus`:
  
  - `StringPlus.StartsWith` and `StringPlus.EndsWith`: predicates shaped like `StringPlus.Includes`, with `$then`/`$else`, `selection: 'filter'` and the `$Branch` selectors.
  - `StringPlus.Replace` and `StringPlus.ReplaceAll`: replace the first or every occurrence of a string pattern.
  
  ```ts
  type R = StringPlus.StartsWith<'abc', 'ab'> // true
  type R = StringPlus.ReplaceAll<'a.b.c', '.', '/'> // 'a/b/c'
  ```
- d884894: Add `$DefineInputOptions` and `$DefineBranchOptions`.
  Add support of handing `$any`, `$unknown`, `$never` for `IsAny`.
  
  Add `$ResolveBranch` that fixes the `unknown` pass-through issue.
  
  The types will be able to use in the form of `IsAny<T, { $then:..., $else:...}>`, hopefully.
  
  It's still not recommended doing so, but at least it will not produce weird results.
  
  Will need to convert other types to support that and add tests for them.
- e5d3af3: Add `testType.callableWith` and `testType.constructibleWith`, which check that a function can be called, or a class constructed with `new`, with a list of argument types.
  The check passes when one of the overloads accepts the arguments, which `equal` on `Parameters<F>` cannot express because it keeps only the last overload.
  
  ```ts
  function f(value: string): string
  function f(value: number, radix: number): string
  
  testType.callableWith<typeof f, [string]>(true)
  testType.callableWith<typeof f, [number]>(false)
  testType.constructibleWith<DateConstructor, [number, number]>(true)
  ```
  
  Both are also available on `testType.of(value)` and `testType.defer`.
- 057081a: Name the check, the actual type and the expected type when an immediate `testType` check fails.
  
  `testType.equal<string, number>(true)` failed with `Argument of type 'true' is not assignable to parameter of type 'false'`.
  It now fails with `... parameter of type 'false | Failed<"equal", string, number>'`, the same `testType.Failed` a `testType.defer` check reports.
  Checks are called the same way. The new `testType.Expectation` type is the `expected` parameter of every immediate check, including `testType.property`, `testType.callableWith`, `testType.constructibleWith` and the checks `testType.of(value)` returns.
- 8c2e329: Add `parameters`, `returns` and `resolves` to `testType.Subject`, so `testType.of(value)` can check a function's parameters, its return type, or what a promise resolves to with any `testType` check.
  
  ```ts
  testType.of((a: number) => String(a)).parameters.equal<[a: number]>(true)
  testType.of((a: number) => String(a)).returns.equal<string>(true)
  testType.of(async () => 1).returns.resolves.equal<number>(true)
  ```
  
  On a subject that is not a function (or not a `PromiseLike` for `resolves`), the member is a `testType.Failed` with no checks, so a check on it fails to compile.
- 3f63493: Add `testType.of(value)`, which checks the type of a value without naming a variable and writing `typeof`.
  It returns a `testType.Subject<T>` holding every `testType` check with the subject bound to the type of `value`.
  
  ```ts
  testType.of([1, 2].map(String)).equal<string[]>(true)
  testType.of('a' as const).string<{ exact: true }>(false)
  ```
  
  An inline literal widens as in any generic call, so write `as const` to keep it narrow.
- 58c425b: Add `testType.property<T, K>(expected)`, which checks that type `T` has the key `K`.
  It is `testType.true<HasKey<T, K>>(expected)` under a name, with a deferred form and a `testType.of(value).property<K>()` counterpart.
  
  ```ts
  testType.property<{ a?: 1 }, 'a'>(true)
  testType.property<{ a: 1 }, 'a' | 'b'>(false) // every key in `K` must be present
  testType.of({ a: 1 }).property<'a'>(true)
  ```
- c56d4a0: Change `$ResolveBranch` type parameters order.
  `T` is moved to the last position as `D` (as it is the default value), and made optional.
- c87ca35: `testType` type checks accept options.
  
  Each check now takes an optional second type parameter carrying the behavioral
  options of the `IsXXX` type behind it — `testType.$Options` is
  `{ distributive?: boolean; exact?: boolean }`. `canAssign` and
  `strictCanAssign` take it as their third and accept `distributive` only.
  
  ```ts
  testType.string<'a', { exact: true }>(false)
  testType.array<[string], { exact: false }>(true)
  testType.string<'a' | 1, { distributive: true }>(true)
  testType.strictCanAssign<number | string, number, { distributive: true }>(true)
  ```
  
  Options are merged over each method's own defaults, so the existing
  no-options call form keeps the behavior it has always had. The parameter
  defaults to `{}` and sits after the type under test, so inference at existing
  call sites is unchanged — the whole suite type-checks unmodified on TypeScript
  5.4 through 7.
  
  `any`, `unknown`, `never` and `equal` take no options — none of the types
  behind them has a distributive or exact dimension. A new guide,
  [Migrating from Then/Else to $Options][migration], documents how that older
  signature maps onto `$O` and which types have yet to move.
  
  [migration]: https://cyberuni.github.io/type-plus/guides/migrating-then-else-to-options/
- cb37ca4: Add `AdjustExactOptionalProps`.
- 7116392: Add `Box<T>` to box primitive types to their boxed types.
- cbab0f0: Add `.$Fn` to the two-input predicates `Assignable`, `NotAssignable`, `Equal`, `HasKey` and `IsOptionalKey`.
  
  A type function has one input, so the entry being checked is the function's input and the other input is fixed as `.$Fn`'s first type parameter, ahead of the options:
  
  ```ts
  type R = TuplePlus.Filter<[1, number, 1], Equal.$Fn<1>> // [1, 1]
  type R = TuplePlus.Find<[string, 1], Assignable.$Fn<number>> // 1
  type R = TuplePlus.Filter<[{ a: 1 }, {}], HasKey.$Fn<'a'>> // [{ a: 1 }]
  ```
  
  `Equal.$Fn<X>` gives `Filter`, `Find` and `DropMatch` an exact match, which is what `Some`'s `'strict'` mode does.
- 4dc227a: Update `IsObject` and variants
- cca9408: Let the collection types take type-plus predicates as type functions.
  
  `$Fn` is a type function and `$Fn.Apply<F, A>` calls it.
  `TuplePlus.Filter`, `TuplePlus.Find`, `ArrayPlus.Find`, `Some`, `DropMatch` (and `TuplePlus.DropMatch`, `ArrayPlus.DropMatch`) accept either a plain type, matched with `extends` as before, or a `$Fn`, which matches when it returns `true`.
  `IsObject.$Fn<$O>` is `IsObject` as a type function with its options applied, and `$Fn.Not<F>` negates one.
  
  ```ts
  type R = TuplePlus.Filter<[1, { a: 1 }, 'x', object], IsObject.$Fn<{ exact: true }>> // [object]
  type R = TuplePlus.Filter<[1, { a: 1 }, 'x', object], $Fn.Not<IsObject.$Fn>> // [1, 'x']
  ```
  
  A plain type costs about 10 more instantiations per `Filter` call on a 10-entry tuple (TypeScript 6.0, 100 distinct inputs).
  Calling a `$Fn` costs about 6 per entry on top of the predicate itself.
- b364e73: Export `$Exact`.

### Patch Changes

- 3d17bac: Remove the unused `tersify` dependency.
  Nothing in `type-plus` imports it since the deprecated exports were removed, and it pulled in `acorn`, about 1.3 MB per install.
- 16934d0: Mark the `typescript` peer dependency as optional.
  
  npm 7 and later install a required peer automatically, so every install of `type-plus`, including transitive ones from packages that only use its runtime functions, pulled in TypeScript 7 and its native compiler binary, about 30 MB.
  The `>= 5.4.0` range still applies when TypeScript is installed.
- 7fd4ff7: Drop the beta wording from the readme and summarize what changes from 7.x.
  Correct the TSDoc examples of `IsBoolean`, `IsEqual`, `IsNull`, `IsSymbol`, `IsUndefined`, `IsVoid`, `Assignable` and `NotAssignable` that did not match what the types return.
- b95ea3b: Accept a type function (`$Fn`) in `ArrayPlus.Filter`, and so in `Filter` and `KeepMatch` on an array.
  
  `Filter<Array<1 | { a: 1 }>, IsObject.$Fn>` returned `never[]`, because `ArrayPlus.Filter` compared the element type against the function with `extends`.
  It now keeps the members of the element type that the function returns `true` for (`Array<{ a: 1 }>`), and returns `never[]` when the function matches none of them.
- 4ae069b: Fix `IsPositive<number & { a: 1 }>` should return `boolean`
- 3bcc45a: Document that `NumericToString` is the inverse of `StringToNumber`, `StringToBigint` and `StringToNumeric` alike, so the casts need no `NumberToString` or `BigintToString`.
  `StringToNumber` and `StringToBigint` now say which strings they reject and point to `StringToNumeric` and `NumericToString`.
- e110219: Fix `$ResolveOptions` type to handle `undefined` value.
- 973cc4a: Move source under `packages/type-plus`.
- 929fb13: Add `typescript` peer dependency (v5.6.0 or higher).
- 3ed4dce: Optimize `SplitAt` by moving never check of `DeleteCount` to the top.
- ac73d79: Removing incorrect usage of the `typesVersions` field in `package.json`.
- 5535a4a: fix `IsArray<never[]>`
- e6a3001: Fix `Merge` and `ObjectPlus.Merge` dropping `readonly` when the two types are disjoint.
  
  `{ ...a, ...b }` copies property values onto a fresh object, so the result is always
  writable. The disjoint fast path returned `A & B` unchanged, which kept `readonly` from
  either side. Because a get-only accessor is a `readonly` property, that made a getter
  merge in as a read-only property instead of a plain data property:
  
  ```ts
  type R = Merge<{ get config(): ResolvedConfig }, { a: string }>
  // was: { readonly config: ResolvedConfig } & { a: string }
  // now: { config: ResolvedConfig; a: string }
  ```
  
  Closes [#598](https://github.com/unional/type-plus/issues/598).
- bbe256c: Remove `exports.default` in `package.json`.
  
  That provide the wrong file to systems expecting CJS.
  May need to add a different one for browser-spec.
- e58fac6: Ship a `cjs/package.json` marker so `require('type-plus')` works again.
  
  The package root declares `"type": "module"`, so Node treated the CommonJS
  output in `cjs/` as ESM. `cjs/index.js` then resolved its own `require()`
  calls against the caller instead of against the package, and every CJS
  consumer failed with `Cannot find module './array/array_plus.js'`.
  
  The build now writes `cjs/package.json` (`{"type":"commonjs"}`) and, for
  symmetry, `esm/package.json` (`{"type":"module"}`) after each compile. The
  7.x build emitted the CJS marker via `buddy ts build cjs`; moving to a plain
  `tsc` emit dropped it.
- 7227250: Simplify `Omit` type as the simpler code is working with typescript 5.4
- 8901e75: Work around excessive stack depth error in TS 5.4 for type `Zeros`.
- 10f7636: Keep the `?` and `readonly` modifiers of `A` in `LeftJoin`.
  
  `LeftJoin<{ a?: number; b?: string }, { b: boolean }>` returned `{ a: number; b: boolean }`: the properties carried over from `A` lost their modifiers.
  It now returns `{ a?: number; b: boolean }`, and a `readonly` property of `A` stays `readonly`.
  On a key that both `A` and `B` declare, `B` still wins the type and the modifiers.
- af380ad: Remove the unreferenced half of the legacy `src/**/readme.md` documentation
  tree, and the stale root `info.md`.
  
  These are v6/v7-era pages documenting an API that no longer exists — for
  example `src/numeric/readme.md` still described `Positive<T>`, `Negative<T>`,
  `Integer<T>`, `IsWhole<T>` and a `NumericType<T, Then, Else>` signature, none
  of which the package exports any more. `src` is listed in `files`, so they were
  shipping in the tarball; 13 of the 33 are gone from it now.
  
  Nothing was lost. The explanation that only lived in these pages was ported to
  the documentation site first: branch-option composition, `$Special`, `$Error` /
  `$InferError` and the `$Type` brand moved onto the *type branching* page, and
  `Equal` — previously undocumented on the site — gained an *Equality* page
  carrying the one-level intersection caveat.
  
  The remaining 20 pages stay for now: `packages/type-plus/readme.md` links into
  them 122 times, so they cannot be removed without rewriting the published
  readme.
- 3c8a66a: Update `AdjustExactOptionalProps` to trim empty object (`{}`) when the input type has only optional or required properties.
- 377d481: Correct the TSDoc for the `string`, `object`, `tuple` and `union` types, and pin every documented
  example to the implementation.
  
  Twenty-four documented claims did not match what the types actually resolve to:
  
  - `IsNotString<never>` and `IsNotString<unknown>` were documented as `false`; the special types are
    not strings, so the negation accepts them and both are `true`. `IsNotString<string | 1, {
    distributive: false }>` was documented as `false` and is `true`.
  - `IsStringLiteral` and `IsNotStringLiteral` illustrated the `exact` option with `'${number}'`, an
    ordinary string literal, where the template literal `` `${number}` `` was meant.
  - `IsObject`'s first example asserted `IsNotObject<object> // true` — the wrong type, and the wrong
    answer for it. The `{ selection: 'filter' }` examples for `IsObject`, `IsNotObject` and
    `IsNotTuple` were missing the option they were demonstrating.
  - `DropLast<[1, 2, 3]>` was documented as `[2, 3]`, copied from `DropFirst`; it is `[1, 2]`.
  - `IsNotTuple<[] | 1, { distributive: false }>` was documented as `false` and is `true`.
  - `TuplePlus.Find<[true, number | string], string>` was documented as `string | undefined`;
    `$unionNotMatch` defaults to `never`, so it is `string`. The example now shows both.
  - `TuplePlus.Filter`'s examples were written as bare `Filter`, which resolves to the unrelated
    array `Filter`, and `UnionType`'s examples were written as `IsUnion`.
  - The branch examples used names that do not exist — `$IsString.$Branch`, `$IsNotStringLiteral.$Branch`
    and the retired `$SelectionBranch` — and two of them named `IsString` in `IsTemplateLiteral`'s docs.
  
  On the docs site, `$ExtractManipulatedString<Uppercase<'abc'>>` was documented as `'abc'`. The
  intrinsic resolves before the type sees it, so the result is `'ABC'`; only an unresolved intrinsic
  can be seen through.
  
  `src/string/string_docs.spec.ts`, `src/object/object_docs.spec.ts`, `src/tuple/tuple_docs.spec.ts`
  and `src/union/union_docs.spec.ts` now pin every documented example with `testType.equal`, so an
  example that drifts from the implementation fails to compile.
- d852d76: Add docs for `ArrayPlus.IsReadonly`.
  
  The following are internal changes thus not considered a breaking change:
  
  - Replace `MergeOptions`/`MergeCases` with `TypePlusOptions.Merge`.
  - Rename `TypePlusOptions.Predicate` to `TypePlusOptions.Selection`.
- fd70b47: `IsNotAny`, `IsNotNever`, `IsNotUnknown`, `IsNotVoid`, `IsNotObject`, `IsNotString` and
  `NotAssignable` skip the options machinery when called without options, like their positive
  counterparts. Results are unchanged.
  
  Instantiations per use without options (TypeScript 6.0 and 7, 300 distinct inputs):
  
  | Type | Before | After |
  | --- | ---: | ---: |
  | `IsNotAny` | 29 | 10 |
  | `IsNotNever` | 29 | 13 |
  | `IsNotUnknown` | 29 | 12 |
  | `IsNotVoid` | 68 | 23 |
  | `IsNotObject` | 61 | 25 |
  | `IsNotString` | 59 | 24 |
  | `NotAssignable` | 67 | 39 |
  
  "Before" already includes the cheaper `$Special` guards from the same release. On 8.0.0-beta.11 each
  type cost 1.5 to 2 times its "Before" figure.
- 29f0d2f: Document the 8 undocumented exports in `src/predicates/` and the 7 branch
  markers in `src/$type/`.
  
  Every `@example` is pinned by a compiled assertion in
  `src/predicates/predicates_docs.spec.ts` and `src/$type/$type_docs.spec.ts`.
  
  `$Then`, `$Else`, `$Selection`, `$Distributive` and `$Exact` are what the
  `$Options`/`$Branch` convention rests on, so they now say what a caller passes
  and what comes back.
  
  Six of the predicates are listed in #665 for removal or migration. Each says so
  in its own TSDoc rather than reading as current API.
- d76aa71: Honor the special-type branch options in `IsPositive`, `IsNegative`, `IsInteger`, `IsNotPositive`, `IsNotNegative` and `IsNotInteger`.
  
  They declared `$any`, `$unknown`, `$never` and `$void` but ignored them. Passing one now overrides that branch:
  
  ```ts
  type R = IsPositive<any, { $any: 1 }> // was false, now 1
  type R = IsNotInteger<never, { $never: 3 }> // was true, now 3
  ```
  
  Without these options the results are unchanged.
- 2aa4e5e: `Add`, `Subtract` and `Multiply` now pass a failed input through the internal
  `NumericStruct` operations instead of unwrapping each input first (#303). The
  results are unchanged, including every `Fail` result and the results for union
  inputs.
- ec50ea6: Document the 9 undocumented exports in `src/math/`.
  
  Every `@example` is pinned by a compiled assertion in
  `src/math/math_docs.spec.ts`, so an example that drifts from the
  implementation fails to build.
  
  The edges these types were missing documentation for are the ones a caller
  cannot guess:
  
  - `GreaterThan` and `Max` accept `bigint` in their constraint but resolve to
    `Fail` for every `bigint` argument.
  - Arithmetic on fractional literals whose result is a whole number resolves to
    an error string rather than a number.
  - `Add`, `Subtract` and `Multiply` are exact decimal, so `Add<0.1, 0.2>` is
    `0.3` where the runtime gives `0.30000000000000004`.
  - Nothing guards overflow past `Number.MAX_SAFE_INTEGER`.
- f7e8f5c: Classify an intersection of a primitive with a record by its primitive constituent, fixing #429.
  
  `IsStringLiteral`, `IsTemplateLiteral`, and their negations read the kind of a string type through
  `` `${T}` ``, and `IsNegative`, `IsPositive`, `IsNotNegative` and `IsNotPositive` read a sign off the
  same template. TypeScript 5.1 stopped reducing an intersection inside a template
  ([microsoft/TypeScript#57918](https://github.com/microsoft/TypeScript/issues/57918), still open), so
  `` `${'abc' & { a: 1 }}` `` stayed unresolved and every one of those types answered as though the
  string or number were not there:
  
  ```ts
  type R = IsStringLiteral<'abc' & { a: 1 }, { exact: true }> // was false, now true
  type R = IsTemplateLiteral<'abc' & { a: 1 }> // was true, now false
  type R = IsNegative<-1 & { a: 1 }> // was false, now true
  ```
  
  The intersected members are now peeled off before the template is built, using TypeScript's
  inference to an intersection target (`T extends infer U & O`) rather than the template reduction TS
  withdrew. Both spellings of the members are handled — one record holding several
  (`'abc' & { a: 1, b: 2 }`) and several records (`'abc' & { a: 1 } & { b: 2 }`).
  
  Two shapes remain unreduced, both for the same upstream reason: an intersected index signature
  (`'abc' & Record<number, unknown>`), whose key is one `String` already declares, and an intersection
  nested inside a string manipulation type (`Uppercase<'' & { a: 1 }>`), which never surfaces as a
  constituent of the outer type.
- c8a49d8: Document the last 30 exports with no TSDoc, and give every family a page on the
  site.
  
  Closes #669. `pnpm docs:llms --undocumented` now reports `0 of 273`.
  
  The 30 fall into two kinds. Eight are the `*Plus` namespace re-exports —
  `ArrayPlus`, `NumberPlus`, `NumericPlus`, `TuplePlus`, `StringPlus` and the
  `B` / `Bit` pair — which are containers, so each gets one comment saying what
  it groups, how it differs from the same names on the top-level surface, and
  that its members carry their own docs. The other 22 are ordinary API and get
  prose plus a compiled example: the JSON types, `nominalMatch`, `isPromise`,
  `mapSeries`, `DropNull` / `DropNullable` / `DropUndefined`, `ToTuple`,
  `as` / `asAny`, `TypePlusOptions`, `AnyConstructor`, `AnyFunction`, `ChainFn`,
  `ContextBaseShape`, `ContextBuilder`, `SystemErrors` and `SystemErrorCodes`.
  
  The five families with no page on the site are resolved. `src/binary/` folds
  into Boolean and Logical, next to the boolean operators it mirrors, and
  `src/class/` folds into Function and Functional, since a class is a constructor
  function. `src/nodejs/`, `src/utils/` and the root files get pages of their own:
  Node.js, Utilities, and Type Sets and JSON. `llms.txt` no longer carries an
  "Undocumented families" bullet.
  
  Checking those examples against the compiler turned up thirteen documented
  claims the implementation disagrees with, corrected here rather than shipped:
  
  - `FindFirst<[true, number | string], string>` is `string`, not
    `string | undefined`; `FindFirst<Array<1 | 2 | 'x'>, number>` is `1 | 2`, not
    `1 | 2 | undefined`; `FindFirst<Array<string | number>, number>` is `number`,
    not `number | undefined`. Same three for `ArrayPlus.Find`.
  - The root cause of those six: `FindFirst` documented its options as
    `$noMatch` and `$unionMiss` defaulting to `undefined`. The real names are
    `$notMatch` and `$unionNotMatch`, and both default to `never`.
  - `KeepMatch<[1, 2, 3], number>` is `[1, 2, 3]`. Nothing is dropped, all three
    are numbers.
  - `FindLast`'s two examples were written as `ArrayPlus.Find<...>`, a different
    type that rejects tuples. The claimed results were right; the symbol was not.
  - `IsNotFunction<Function | 1, { distributive: false }>` is `true`, not
    `false`, and its `$Branch` example had `$Then` and `$Else` the wrong way
    round — `Function` is a function, so `IsNotFunction` takes the else branch.
  - `ExtractFunction`'s example was not valid TypeScript. It is
    `ExtractFunction<(() => void) & { a: 1 }>`.
  - `EitherOrBoth`'s own example called it by its deprecated name, `EitherAnd`.
  
  `IsFunction` and `IsNotFunction` also still referred to `$SelectionBranch`,
  retired in v8, in place of their own `$Branch`. Twenty-four other files still
  do; they belong to families outside this change.
  
  Two generator fixes back the count. `export * as X from './x.js'` aliases a
  *module* symbol, whose file-level doc comment TypeScript does not surface
  through `getDocumentationComment`, so eight namespaces were reported
  undocumented no matter what was written on them; the generator now reads that
  comment. And the coverage sentence used to say "the rest have a name and a
  signature only" when the rest were the `unpartial` re-exports, documented in
  that package.
- 20ded29: Use `fn.apply` instead of spread.
  It has better performance and function that are already bound continue to work as expected.
  
  ```ts
  const bindFn = fn.bind(This)
  
  bindFn.apply(null, args) // `this` is not affected
  ```
- 1617cd3: Cut the type instantiations spent on special types. Results are unchanged.
  
  `$Special` detects `any`, `unknown`, `never` and `void` with cheaper checks, which saves about 28
  instantiations per use in every type built on it. `$MergeOptions` returns the defaults directly when
  there are no options to merge.
  
  `IsAny`, `IsNever`, `IsUnknown`, `IsVoid`, `IsObject`, `IsString` and `Assignable` also skip the
  options machinery when called without options. The four special-type predicates check `T`
  directly. The other three answer through the new `$Special.Values`, which picks an answer by special
  type the same way `$Special` does.
  
  Instantiations per use without options (TypeScript 6.0 and 7, 300 distinct inputs):
  
  | Type | Before | After |
  | --- | ---: | ---: |
  | `IsAny` | 52 | 10 |
  | `IsNever` | 53 | 13 |
  | `IsUnknown` | 52 | 12 |
  | `IsVoid` | 102 | 23 |
  | `IsObject` | 101 | 25 |
  | `IsString` | 97 | 24 |
  | `Assignable` | 123 | 39 |
- 3e4289a: The remaining predicates built on `$Special` skip the options machinery when called without options,
  like `IsString` and `IsObject`. They answer through `$Special.Values`. Results are unchanged.
  
  This covers the `array`, `bigint`, `boolean`, `function`, `null`, `number`, `symbol`, `tuple` and
  `undefined` predicates, `ArrayPlus.IsReadonly`, `IsNumeric`, the numeric literal predicates, and the
  string literal and template literal predicates, each with its `IsNot*` counterpart.
  
  Instantiations per use without options (TypeScript 6.0, 300 distinct inputs; TypeScript 7 is within 2):
  
  | Type | Before | After |
  | --- | ---: | ---: |
  | `IsReadonly` | 40 | 26 |
  | `IsArray` | 63 | 23 |
  | `IsNotArray` | 63 | 23 |
  | `IsBigint` | 60 | 23 |
  | `IsNotBigint` | 59 | 23 |
  | `IsBigintLiteral` | 58 | 36 |
  | `IsNotBigintLiteral` | 60 | 38 |
  | `IsBoolean` | 60 | 23 |
  | `IsNotBoolean` | 59 | 23 |
  | `IsTrue` | 51 | 23 |
  | `IsNotTrue` | 53 | 23 |
  | `IsFalse` | 51 | 23 |
  | `IsNotFalse` | 53 | 23 |
  | `IsFunction` | 58 | 24 |
  | `IsNotFunction` | 59 | 24 |
  | `IsNull` | 51 | 23 |
  | `IsNotNull` | 53 | 23 |
  | `IsNumber` | 58 | 23 |
  | `IsNotNumber` | 58 | 23 |
  | `IsNumberLiteral` | 60 | 38 |
  | `IsNotNumberLiteral` | 60 | 38 |
  | `IsNumeric` | 52 | 23 |
  | `IsNotNumeric` | 52 | 23 |
  | `IsIntegerLiteral` | 84 | 62 |
  | `IsNotIntegerLiteral` | 85 | 63 |
  | `IsPositiveLiteral` | 84 | 62 |
  | `IsNotPositiveLiteral` | 85 | 63 |
  | `IsNegativeLiteral` | 84 | 62 |
  | `IsNotNegativeLiteral` | 85 | 63 |
  | `IsStringLiteral` | 67 | 39 |
  | `IsNotStringLiteral` | 68 | 40 |
  | `IsTemplateLiteral` | 74 | 45 |
  | `IsNotTemplateLiteral` | 76 | 45 |
  | `IsSymbol` | 51 | 23 |
  | `IsNotSymbol` | 53 | 23 |
  | `IsTuple` | 51 | 24 |
  | `IsNotTuple` | 52 | 24 |
  | `IsUndefined` | 51 | 23 |
  | `IsNotUndefined` | 53 | 23 |
- 3dc8849: Preserve `any` and `unknown` in `Properties<T>` so they are returned unchanged instead of mapping to object types. Expand JSDoc with description and examples.
- b480c6c: Update some docs under `numerics`
- f308d82: Accept readonly arrays and tuples in `Reverse`, `DropFirst`, `DropLast`, `CommonPropKeys`, `TuplePlus.CommonPropKeys` and `MapToProp`.
  
  These constrained their input to mutable arrays, so an `as const` tuple failed the constraint.
  `Reverse`, `DropFirst` and `DropLast` keep `readonly` on the result, as `ArrayPlus.Reverse` does:
  `Reverse<readonly [1, 2]>` is `readonly [2, 1]`, and `DropFirst<readonly ['x']>` is `readonly []`.
  Mutable input gives the same result as before.
- 9ed5026: Correct the `src/**/readme.md` pages, which documented a v7 API that no longer exists.
  
  #667 deleted 13 of the 33 legacy readme pages because nothing linked to them. The surviving 20 are
  linked from `packages/type-plus/readme.md` — the npm landing page — and nothing stopped them
  drifting the same way. They had: **40 of their 117 source links pointed at files deleted in the v8
  rewrite**, and the prose around them documented types that are no longer exported.
  
  Replaced with the types that exist, each verified against the compiler:
  
  - `StringType` / `StrictStringType` / `IsStrictString` and their negations →
    `IsString<T, { selection: 'filter' }>` and `{ exact: true }`.
  - `FunctionType` / `StrictFunctionType` and their negations → `IsFunction` and `{ exact: true }`.
  - `ObjectType`, `SymbolType`, `TupleType`, `ArrayType`, `AnyOrNeverType` and their negations →
    `IsObject`, `IsSymbol`, `IsTuple`, `IsAnyOrNever`.
  - `IsStrictNumber` and `IsStrictBoolean` → the `{ exact: true }` option on `IsNumber` and
    `IsBoolean`.
  - The retired `$SelectionBranch` → each type's own `$Branch`, or `$Selection.Branch` for the `Has*`
    family, which has no namespace of its own.
  - `$NeverOptions` / `$NeverBranch` / `$NeverDefault` → the `$Never.*` members that replaced them.
  
  Two claims were wrong on their own terms rather than merely outdated:
  `IsStrictFunction<Function & { a: 1 }>` was documented as `never`; the intersection collapses to
  `Function`, so it is `true`. And `src/null/readme.md` documented a type called `IsNotnull`.
  
  Also fixes three broken links: `./array.find_last.tsl19` (missing `#`), `./array.concat.ts`
  (the file is `array_plus.concat.ts`), and `./src/mix-types/readme.md` on the npm landing page
  (the directory is `mix_types`).
  
  `src/readme_docs.spec.ts` now pins every example on these pages with `testType.equal`, so the same
  drift fails to compile next time.
- eae3b19: Rename the `Seperator` type parameter of `StringSplit` and `StringPlus.Split` to `Separator`. Type parameter names are not part of the call signature, so existing code keeps working.
- 3d56d1a: Fix `IsInteger<number & { a: 1 }>` should returns `boolean`
- 8957681: Correct the TSDoc for the numeric types.
  
  `IsNegative<any>`, `IsPositive<any>`, `IsNotNegative<any>` and `IsNotPositive<any>`
  were documented as `boolean`. The special types are not numeric, so the sign checks
  reject them: `IsNegative<any>` and `IsPositive<any>` are `false`, and their negations
  are `true`. `IsInteger<number>` and `IsNotInteger<number>` were documented as `false`
  and `true`; the wide `number` type contains both integers and non-integers, so both
  resolve to `boolean`.
  
  The numeric predicates now document their `filter` selection, union distribution and
  `$Branch` options in the same shape as the rest of the library, and the stale
  `$SelectionBranch` name in the `number` and `bigint` examples is replaced by the
  `$Branch` each type actually exports.
  
  The `number` examples for disabling union distribution used `number | 1`, which
  TypeScript collapses to `number` — so they demonstrated nothing and stated the wrong
  result. They now use `1 | string`, which is a real union.
  
  Every documented example across `numeric`, `number` and `bigint` is now asserted by
  that type's own spec, so an example that drifts from the implementation fails to
  compile.
- ffc6fae: Ship a generated `llms.txt`.
  
  `llms.txt` is the orientation layer for an agent meeting the library cold: what
  `type-plus` is, the `Is*` / `$Options` / `$Branch` conventions that govern nearly
  every type in it, and which families exist. Per-symbol detail stays in the
  `.d.ts`, which the agent already has.
  
  The file is generated from the exported surface of `src/index.ts` by
  `scripts/generate-llms-txt.mjs`, never hand-written, and `pnpm docs:llms:check`
  fails the build when it drifts. It is listed in `files`, so it reaches
  `node_modules/type-plus/llms.txt`, and it is also published to
  `https://cyberuni.github.io/type-plus/llms.txt`.
- a75d2ee: Report a non-object options argument (`IsObject<T, string>`) as `Type 'string' has no properties in common with type '$Options'`, instead of listing every member of `string` as an unknown option.
- cc94afd: Fix `IsNegative<number & { a: 1 }>` should return `boolean`
- 1e5108d: Add `SubUnion` type.
- bd98d9b: Update runtime dependencies: `tersify` `^3.11.1` -> `^4.0.6` and `unpartial` `^1.0.4` -> `^1.0.7`.
  
  Both are runtime `dependencies` of `type-plus`, so this changes what consumers resolve.
  
  Two consumer-visible consequences, neither of which touches the type-level API:
  
  - `assertType`'s failure message renders the validator through `tersify`, and `tersify@4`
    preserves the quote style of the original source instead of normalising it to double
    quotes. A validator written as `subject => typeof subject === 'boolean'` now reports
    `subject fails to satisfy subject => typeof subject === 'boolean'` rather than
    `... === "boolean"`. Only the diagnostic string changed; the assertion behaviour did not.
  - `unpartial@1.0.7` declares `engines: { node: '>= 20' }`, so the effective Node floor for
    `type-plus`'s runtime dependencies is Node 20. `tersify@4` also targets ES2020 (it was
    ES5 in v3).
- 3a10ccb: Retire the `*_docs.spec.ts` convention. A test belongs with the behavior it
  checks, not with where the claim came from.
  
  #662 introduced one file per family collecting every assertion that mirrored a
  TSDoc `@example`, and #672 through #674 extended it. That split the suite along
  the wrong axis: `IsNumber`'s union behavior was asserted in both
  `is_number.spec.ts` and `number_docs.spec.ts`, and a reader of either had no
  way to know the other existed.
  
  All twenty of those files are dissolved into the per-symbol specs, each
  assertion placed under the test that already covers that behavior. Most were
  duplicates and are simply gone — 214 of them in `number` and `numeric` alone,
  where the per-symbol specs already made every claim. What survived is what the
  per-symbol specs were missing, and pulling it across exposed real gaps:
  `Increment` and `Decrement` had no test anywhere, `Widen` had no spec file at
  all, and `Abs` covered neither zero nor a floating-point input.
  
  `llms.txt` no longer claims that a named list of families has every example
  pinned. That sentence was derived from a glob for `*_docs.spec.ts`, which only
  ever proved the file existed, and there is no honest way to compute it now.
  `AGENTS.md` states the rule that replaces it.
- e4a3bc0: Stop emitting `esm/package.json`, and declare `"sideEffects": false` in the
  `cjs/package.json` marker.
  
  The package root already declares `"type": "module"`, so `esm/*.js` are ESM by
  inheritance — the marker restated what was already true. It was also costing
  consumers tree-shaking. Bundlers read `sideEffects` from the nearest
  `package.json` describing a module, and `esm/package.json` became that file for
  every ESM entry point while carrying no `sideEffects` field, so webpack fell
  back to assuming side effects. Bundling an ESM consumer that imports a single
  symbol produced 32,779 bytes across 21 modules with the file present and 707
  bytes across 2 modules without it. Rollup with `@rollup/plugin-node-resolve`
  produced byte-identical output either way — its own static analysis drops the
  unused modules regardless — so this was a webpack-class regression, not a
  universal one.
  
  The `cjs/package.json` marker stays: without it Node reads `cjs/index.js` as
  ESM and its `require()` calls resolve against the caller. It now also carries
  `"sideEffects": false`, since it shadows the root field for CJS consumers the
  same way.
- a483bc7: Fix TSDoc copy-paste bugs and tag drift.
  
  The `$` type util docs of `IsNotBigintLiteral`, `IsNotSymbol`, `NotAssignable`, `IsNotTuple`, `IsNotObject`, `IsVoid`, `IsNotVoid`, `IsNotUndefined`, `IsNotStringLiteral` and `IsNumeric` described the wrong type or dropped the negation; they now describe what each checks.
  `IsTemplateLiteral`, `IsNotTemplateLiteral`, `IsAny` and the `logical` predicates now use the same `🎭 *predicate*` and `🔢 *customize*` tags as every other predicate.
  
  `EitherOrBoth`, `PrimitiveTypes`, `ComposableTypes` and `NonComposableTypes` now carry a tag and a pinned `@example`.
- 383e276: Fill TSDoc and `@example` gaps on public exports.
  
  Newly documented: `ArrayPlus.PadStart`, `stub.build` and `stub.builder`.
  The `ArrayPlus.Reverse` doc comment was a plain `/*` comment and did not show up in the `.d.ts`; it now does.
  `stub.build` and `stub.builder` carry their TSDoc on a merged `stub` namespace, because the `.d.ts` emit dropped it from the expando assignments.
  
  Added `@example`s to `At`, `Tail`, `UnionKeys`, `UnionOfValues`, `SubUnion`, `Widen`, `Partial`, `PartialPick`, `PartialOmit`, `Pick`, `Omit`, `OptionalProps`, `ExtractFunction`, `ExcludePropType`, `KeyTypes`, `AdjustExactOptionalProps`, `RecursiveIntersect`, `And`, `Or`, `Not`, `Xor`, `Brand`, `Flavor`, `StringToNumber`, `StringToBigint`, `StringToNumeric`, `NumericToString`, and the `$Any`, `$Never`, `$Unknown` and `$Void` markers, whose examples were pseudo-code before.
  A `testType.equal` in each symbol's spec pins every example.
  
  Fixed two wrong examples: the `selection: 'filter'` example of `HasUndefined` left out the option, and one `PadStart` line said it showed an ignored `MaxLength` but showed padding.
- 37e47dc: Remove `$Exact` branch type. It is not needed anymore.
- 214a71c: Link the readme to the new [v7 to v8 migration guide](https://cyberuni.github.io/type-plus/guides/migrating-to-v8/), which lists every breaking change with a before and after example.
  
  Correct the `ObjectPlus.Merge` signature in `src/object/readme.md`: it takes `A` and `B` only, since its unused options parameter was removed in 8.0.
- f3ae938: Document the v8 beta status in the readme.
  
  v8 is in active development again on the `beta` dist-tag, and breaking changes are
  expected between beta releases. The readme now says so, and tells consumers on the beta
  to pin an exact version and upgrade deliberately, or to stay on the latest official
  release until v8 is stable.
- 2a0189e: A whole-number result from fractional inputs is now a numeric literal.
  
  `Add<1.5, 2.5>` is `4`, `Subtract<1.5, 0.5>` is `1` and `Multiply<0.5, 4>` is `2`.
  Each used to resolve to an error string such as `"The value '4.0' cannot be represented as bigint or number"`.
  `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual`, `Max` and `Min` now compare a fractional pair whose difference is a whole number: `GreaterThan<1.5, 2.5>` is `false` instead of `never`.
- 46e6185: Document the 36 undocumented exports in `src/object/`.
  
  Every `@example` is pinned by a compiled assertion in
  `src/object/object_docs.spec.ts`, so an example that drifts from the
  implementation fails to build.
  
  Four of the newly documented types do not do what their names say. The
  documentation records the behavior rather than changing it:
  
  - `KnownKeys<T>` resolves to `never` for every `T` on every supported
    TypeScript version.
  - `KeysOfOptional<T>` returns `keyof T` when every property is required, and
    `never` as soon as one is optional.
  - `RecursiveRequired<T>` does not descend into optional properties.
  - `hasKey()` and `hasProperty()` test truthiness rather than key presence, and
    `getField()` replaces any falsy value with the default.

## 8.0.0-beta.12

### Major Changes

- 78c4ac8: Answer `any`, `unknown`, `never` and `void` with TypeScript's own assignability relation in
  `CanAssign`, `IsAssign`, `StrictCanAssign`, `Assignable` and `NotAssignable`.
  
  `CanAssign<A, B>` was a bare `A extends B` behind a `boolean` guard. `extends` is not
  assignability: it gets all three special types wrong, and `boolean extends A` swallowed `any`
  and `unknown` on the way past. The rule now applied everywhere is the compiler's:
  
  - `any` is assignable to every type except `never`, and every type is assignable to `any`.
    The relation is **symmetric** for `any`, exactly as it is in TypeScript — both
    `const b: number = a` and `const c: any = n` compile.
  - `unknown` is the top type: everything is assignable to it, and it is assignable only to
    `any` and `unknown`.
  - `never` is the bottom type: it is assignable to everything, and nothing but `never` is
    assignable to it.
  - `void` is not special to the relation and is answered structurally.
  - Unknown-like unions such as `{} | null | undefined`, which TypeScript relates to `unknown` in
    both directions, are compared structurally rather than answered as `unknown`.
  
  Before / after:
  
  ```ts
  type R = CanAssign<any, number> // was false,  now true    <- #349
  type R = CanAssign<never, any> // was never,  now true
  type R = CanAssign<never, number> // was never,  now true
  type R = CanAssign<never, unknown> // was never,  now true
  type R = CanAssign<never, never> // was never,  now true
  
  type R = StrictCanAssign<unknown, number> // was true,   now false
  type R = Assignable<unknown, 1> // was true,   now false
  type R = NotAssignable<unknown, 1> // was false,  now true
  
  type R = Assignable<1, void> // was true,   now false
  type R = Assignable<void, 1> // was true,   now false
  type R = NotAssignable<undefined, void> // was true,   now false
  ```
  
  `Assignable` and `NotAssignable` had no `$void` branch at all, so a `void` on either side fell
  through `$Special` to an unconditional `$then`. That is why the two of them, which are supposed to
  be complements, both answered `true` for `<1, void>` and both answered `true` for `<undefined, void>`.
  
  Unchanged: distribution over unions (`CanAssign<number | string, number>` is still `boolean`),
  the `boolean` special case (`CanAssign<boolean, false>` is still `false`), the `$any` / `$unknown`
  / `$never` branch overrides, and `Assignable.$` / `IsExtend`, which remain the raw
  `A extends B` forms for anyone who wants the unadorned behavior.
  
  Closes [#349](https://github.com/unional/type-plus/issues/349).
- bee62fe: Make the branch markers named interfaces, and declare every predicate's `$Options` as an interface.
  
  `$Then`, `$Else`, `$Any`, `$Unknown`, `$Never`, `$NotNever` and `$Void` were string subtypes built
  on `$Type`. They are now interfaces extending `$Branch`, which carries the branch name in a
  namespaced string key:
  
  ```ts
  export interface $Branch<P extends `$${string}`> {
  	readonly '~type-plus/branch': P
  }
  export interface $Then extends $Branch<'$then'> {}
  ```
  
  `$Branch.$Key` names that key (`'~type-plus/branch'`), so type-level code can read a marker's
  name with `$B[$Branch.$Key]` without spelling the key out.
  
  Markers print by name in hovers and errors, are no longer strings, and stay distinct from each other:
  
  ```ts
  const a: $Then = 1
  // was: Type '1' is not assignable to type '$<"branch", "$then"> & "$then"'.
  // now: Type 'number' is not assignable to type '$Then'.
  
  type R = IsString<$Then> // was true, now false
  ```
  
  The `$Options` of each predicate (`IsObject.$Options`, `IsNever.$Options`, `Assignable.$Options`,
  and 60 more) is now an `interface … extends …` instead of an intersection alias. Expanding one
  now shows `$Options` instead of `$Selection.Options & … & $InputOptions<($<"branch", "$any"> & "$any") | …>`,
  and each use costs 2 to 4 fewer type instantiations.
  
  **Breaking** only for code that:
  
  - reads `_$value` (or `$Type.$ValueKey`) on a marker — read `$Branch.$Key` instead, or match
    the marker with `extends`;
  - relies on a marker being a string, such as `$Then extends string` or `$Then extends '$then'`.
  
  Refs [#689](https://github.com/cyberuni/type-plus/issues/689).
  Closes [#684](https://github.com/cyberuni/type-plus/issues/684).
- 20f127c: Rename `$ExtractManipulatedString` to `ExtractManipulatedString`.
  
  A leading `$` marks the type-branching machinery (`$Then`, `$Else`, `$Selection`, `X.$Options`).
  `ExtractManipulatedString` is a string util that takes no part in it, so the prefix misled.
  The type is new in 8.0, so no stable release is affected.
  
  Migration: replace `$ExtractManipulatedString<T>` with `ExtractManipulatedString<T>`.
- 1069119: Remove the types and functions deprecated in v7.
  
  | Removed | Replacement |
  | --- | --- |
  | `First` | `FindFirst`, `ArrayPlus.Find` |
  | `isType.t()` | `isType()`, `testType.true()` |
  | `isType.f()` | `isType()`, `testType.false()` |
  | `isType.never()` | `isType()`, `testType.never()` |
  | `isType.equal()` | `testType.equal()` |
  | `CommonKeys` | `CommonPropKeys` |
  | `PadLeft` | `PadStart` |
  
  `isType()` itself is unchanged — only the `t`, `f`, `never` and `equal` members hanging off it are gone.
  
  Newly deprecated, to be removed in the next major:
  
  | Deprecated | Replacement |
  | --- | --- |
  | `Concat` | `ArrayPlus.Concat` |
  | `drop()` | none — the type does not sufficiently cover the use cases |
- abb9141: Stop exposing implementation helpers as public namespace members.
  
  157 helpers were reachable from the package entry, for example `IsNumber._D`, `IsBigint._SD`,
  `IsIntegerLiteral._L`, `IsNever._O`, `Pick._`, `Some._Fn`, `$Fn._Test`, `$StrictOptions._Message`,
  `ArrayPlus.IndexAt._`, `TuplePlus.Filter._Fn`, and every `X.$UtilOptions`.
  The undocumented `Some.Strict`, `Some.StrictArray`, `Some.StrictTuple`, `Some.Loose`, `Some.LooseArray`
  and `Some.LooseTuple` were public too.
  They are now unexported module-level types, so they no longer show up in autocomplete and can change
  without a breaking release. The public types they back behave the same.
  
  Migration:
  
  - `X._*` and `Some.Strict*`/`Some.Loose*`: use the public type (`IsNumber<T>`, `IsNumber.$<T, $O>`,
    `Some<A, C>`) instead.
  - `X.$UtilOptions`: spell out the options it stood for. For `Assignable` and `NotAssignable` that is
    `$Selection.Options & $Distributive.Options`; the predicates that take `exact` add `& $Exact.Options`.
  - `$StrictOptions._Message<K, A>`: read the message off the constraint,
    `$StrictOptions<{ [k in K]: unknown }, A>[K]`.
- f1fef6d: Merge `Equal` into `IsEqual<A, B, $O>`, move `IsLiteral` and `Some` onto `$Options`,
  and remove the last deprecated positional aliases (#707).
  
  **Behavior change: `IsEqual` no longer treats symbols as equal to each other.**
  The old `IsEqual` fell back to "both are symbols, so equal" whenever the structural check failed.
  It now uses `Equal`'s implementation, which has no such fallback:
  
  | | before | after |
  | --- | --- | --- |
  | `IsEqual<typeof s1, typeof s1>` | `true` | `true` |
  | `IsEqual<typeof s1, typeof s2>` (two distinct `unique symbol`s) | `true` | `false` |
  | `IsEqual<typeof s1, symbol>` | `true` | `false` |
  
  `testType.equal` routes through `IsEqual`, so an assertion such as
  `testType.equal<typeof s, symbol>(true)` now fails to compile and must become `(false)`.
  
  `IsEqual` and `IsNotEqual` take the `$Options` object in place of positional `Then`/`Else`,
  and gain `{ selection: 'filter' }`, `$Branch` and `$Fn`.
  `IsNotEqual<A, B, { selection: 'filter' }>` keeps `A` when it differs from `B`,
  which is the filter form #275 asked for.
  
  `Some`'s `Mode` moves into `$O` as `mode`, beside `selection` and the branch overrides.
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `Equal<A, B, $O>` | `IsEqual<A, B, $O>` |
  | `Equal.$Fn`, `Equal.$Branch`, `Equal.$Same`, ... | `IsEqual.$Fn`, `IsEqual.$Branch`, `IsEqual.$Same`, ... |
  | `IsEqual<A, B, Then, Else>` | `IsEqual<A, B, { $then: Then; $else: Else }>` |
  | `IsNotEqual<A, B, Then, Else>` | `IsNotEqual<A, B, { $then: Then; $else: Else }>` |
  | `NotEqual<A, B>` | `IsNotEqual<A, B>` |
  | `IsLiteral<T, Then, Else>` | `IsLiteral<T, { $then: Then; $else: Else }>` |
  | `Some<A, C, 'strict'>` | `Some<A, C, { mode: 'strict' }>` |
  | `Some<A, C, Mode, Then, Else>` | `Some<A, C, { mode: Mode; $then: Then; $else: Else }>` |
  | `CanAssign<A, B>`, `IsAssign<A, B>` | `Assignable<A, B>` |
  | `StrictCanAssign<A, B>` | `Assignable<A, B, { distributive: false }>` |
  | `Extendable<A, B>` | `Assignable.$<A, B, { selection: 'filter' }>` |
  | `NotExtendable<A, B>` | `NotAssignable.$<A, B, { selection: 'filter' }>` |
  | `IsExtend<A, B, Then, Else>` | `Assignable.$<A, B, { $then: Then; $else: Else }>` |
  | `IsNotExtend<A, B, Then, Else>` | `NotAssignable.$<A, B, { $then: Then; $else: Else }>` |
  
  `StringIncludes` and `NotUnknownOr` keep their positional parameters by design.
- 0523360: Remove `LooseArrayType`, `IsLooseArray`, `NotLooseArrayType` and `IsNotLooseArray`.
  
  These were a stopgap added while `ArrayType` still did a strict, tuple-excluding
  check (#330). `ArrayType` and its variances are gone in 8.0.0, and their
  replacement `IsArray` is loose by default — a tuple is an array, the same way a
  string literal is a `string` for `IsString`. That leaves the stopgap with nothing
  to stop.
  
  Migration:
  
  | Removed | Replacement |
  | --- | --- |
  | `LooseArrayType<T>` | `IsArray<T, { selection: 'filter' }>` |
  | `IsLooseArray<T>` | `IsArray<T>` |
  | `NotLooseArrayType<T>` | `IsNotArray<T, { selection: 'filter' }>` |
  | `IsNotLooseArray<T>` | `IsNotArray<T>` |
  
  The filter form is not a literal drop-in: `IsArray` distributes over unions, so
  `IsArray<number[] | 1, { selection: 'filter' }>` is `number[]`, where
  `LooseArrayType<number[] | 1>` returned the whole `number[] | 1`.
  
  For anyone who relied on the old strict `ArrayType` behaviour, that is
  `IsArray<T, { exact: true }>` (`{ selection: 'filter', exact: true }` to filter).
  
  `ArrayPlus.IsReadonly` is now built on `IsArray`; its behaviour is unchanged.
- 47222b5: Make the `ArrayPlus`, `MathPlus`, `NumericPlus`, `ObjectPlus`, `StringPlus`, `TuplePlus` and `Bit` namespaces show their TSDoc on hover.
  
  Six of them were `export * as X` re-exports of a module. TypeScript never attaches a doc comment to such a namespace, so hovering `ArrayPlus` showed nothing. All seven are now declared namespaces whose members alias the types they group. The members are the same types as before.
  
  **Breaking, for `verbatimModuleSyntax` only.** A declared namespace exists only at the type level, so the package no longer exports an (empty) runtime object for `ArrayPlus`, `MathPlus`, `NumericPlus`, `ObjectPlus` or `TuplePlus`. Under `verbatimModuleSyntax`, a value import of one now fails with TS1484. `StringPlus` and `Bit` already worked this way.
  
  Migration: import them as types.
  
  ```ts
  import type { ArrayPlus } from 'type-plus'
  // or
  import { type ArrayPlus, testType } from 'type-plus'
  ```
- 3fbd3dc: Honor `exact` on the numeric sign and integer predicates, and add the literal variants.
  
  `IsPositive`, `IsNegative`, `IsInteger`, `IsNotPositive`, `IsNotNegative` and `IsNotInteger`
  declared `exact` and never read it. The option compiled and did nothing. It now follows the string
  family, where `exact` separates the wide type from its literals: with `exact: true` only the wide
  `number` and `bigint` match, and every literal answers the `$else` branch. The sign of a wide type
  is unknown, so it stays `boolean`.
  
  ```ts
  type R = IsPositive<number, { exact: true }> // boolean
  type R = IsPositive<1, { exact: true }> // was true, now false
  type R = IsInteger<bigint, { exact: true }> // true
  type R = IsNotInteger<1, { exact: true }> // was false, now true
  ```
  
  The other half of the split is new: `IsPositiveLiteral`, `IsNegativeLiteral`, `IsIntegerLiteral`,
  `IsNotPositiveLiteral`, `IsNotNegativeLiteral` and `IsNotIntegerLiteral` match only literals, the
  way `IsNumberLiteral` does for `IsNumber`.
  
  ```ts
  type R = IsPositiveLiteral<1> // true
  type R = IsPositiveLiteral<1n> // true
  type R = IsPositiveLiteral<-1> // false
  type R = IsPositiveLiteral<number> // false
  type R = IsIntegerLiteral<1.1> // false
  ```
  
  They do not take `exact`. On strings `exact` excludes template literal types such as `${number}`;
  numbers have no equivalent middle case — a numeric enum member and a literal intersected with a
  record are both literals either way — so the option would compile and do nothing.
  
  For the same reason `exact` is **removed** from `IsNumberLiteral`, `IsNotNumberLiteral`,
  `IsBigintLiteral`, `IsNotBigintLiteral` and `IsNumeric`, none of which ever read it.
  
  **Breaking** for code that:
  
  - passes `{ exact: true }` to `IsPositive`, `IsNegative`, `IsInteger`, `IsNotPositive`,
    `IsNotNegative` or `IsNotInteger` — the option used to be ignored and now changes the answer.
    Drop it to keep the old result, or reach for the matching `*Literal` type;
  - passes `exact` to `IsNumberLiteral`, `IsNotNumberLiteral`, `IsBigintLiteral`,
    `IsNotBigintLiteral` or `IsNumeric` — with `$StrictOptions` that is now a compile error. Drop it;
    the result is unchanged.
  
  Calls that pass no `exact` answer exactly as before.
  
  Closes [#695](https://github.com/cyberuni/type-plus/issues/695).
- 3710c48: `ArrayPlus.IndexAt` now takes an options object instead of positional fallback type parameters.
  
  The three positional parameters `Fail`, `Upper`, and `Lower` are replaced by
  `Options`, which covers five cases:
  
  | Option | Applies when | Default |
  | --- | --- | --- |
  | `$never` | `A` is `never` | `never` |
  | `$array` | `A` is an array (not a tuple) | `N` |
  | `caseEmptyTuple` | `A` is `[]` | `never` |
  | `caseUpperBound` | `N` is past the upper bound | `A['length']` |
  | `caseLowerBound` | `N` is past the lower bound | `0` |
  
  The `$never` and `$array` cases are new: they were previously not customizable.
  Only the cases you specify are overridden; the rest keep their defaults.
  
  Migration:
  
  ```ts
  // before
  type R = IndexAt<[1], 1, 'f', 'u', 'l'>
  // after
  type R = IndexAt<[1], 1, { caseEmptyTuple: 'f'; caseUpperBound: 'u'; caseLowerBound: 'l' }>
  ```
  
  Note that the old `Fail` parameter also covered the `A is never` case.
  If you relied on that, set `$never` to the same type as `caseEmptyTuple`.
  
  Default behavior is unchanged, so `IndexAt<A, N>` and `ArrayPlus.At` /
  `ArrayPlus.IsIndexOutOfBound` are not affected.
- 3889802: Move `ArrayPlus.IsReadonly`, `IsEmptyObject`, `IsRecord` and `IsDisjoint` onto `$O` (#720).
  
  Each now takes `$O extends $StrictOptions<$O, X.$Options> = {}` and exports `$Options`, `$Default`,
  `$Branch` and `$Fn`, so it gains `$then`/`$else`, `{ selection: 'filter' }` and the `$Then`/`$Else`
  branch selectors. `IsDisjoint.$Fn<B>` fixes `B` and takes `A` as the input, like the other two-input
  predicates. The default call form of `IsEmptyObject`, `IsRecord` and `IsReadonly` gives the same result
  as before.
  
  **Breaking: `ArrayPlus.IsReadonly` drops its legacy options.**
  `IsReadonly.Options` and `IsReadonly.DefaultOptions` are replaced by `IsReadonly.$Options` and
  `IsReadonly.$Default`. The `$notArray` branch is removed: a value that is not an array now resolves to
  `$else`, and passing `$notArray` is a compile error. The `$never` branch stays, and `$any`, `$unknown`
  and `$void` are added.
  
  **Behavior change: `IsDisjoint` now always returns `true` or `false`.**
  It checks `keyof A & keyof B` for shared keys, which fixes two wrong results:
  
  | | before | after |
  | --- | --- | --- |
  | `IsDisjoint<{ a: 1; c: 1 }, { a: 1; b: 1 }>` (each side has a key the other lacks) | `boolean` | `false` |
  | `IsDisjoint<{ a: 1 }, {}>` | `never` | `true` |
  
  `ANotB`, `KeysWithDiffType`, `LeftJoin` and `Merge` only test `IsDisjoint<A, B> extends true`, so
  their results do not change.
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `IsReadonly<A, IsReadonly.Options>` | `IsReadonly<A, IsReadonly.$Options>` |
  | `IsReadonly.DefaultOptions` | `IsReadonly.$Default` |
  | `IsReadonly<A, { $notArray: X }>` | `IsArray<A, { $then: IsReadonly<A>; $else: X }>` |
  | `IsReadonly<A, { $then: T; $else: E; $notArray: E }>` | `IsReadonly<A, { $then: T; $else: E }>` |
- 30f35be: Remove `IsStrictFunction` and `IsNotStrictFunction`. Use `IsFunction<T, { exact: true }>` and `IsNotFunction<T, { exact: true }>` instead; they give the same result for every option.
  
  `IsFunction` and `IsNotFunction` now honor `exact`. With `{ exact: true }` they match only the type `Function` itself, not a function signature. Before, `IsFunction` accepted `exact` and ignored it, and `IsNotFunction` rejected it. `IsFunction<() => void, { exact: true }>` is now `false`; it was `true`.
  
  `testType.strictFunction` still works and is now built on `IsFunction` with `exact: true`. Passing `exact: false` to it does not loosen the check.
  
  Every predicate with `$Options` now exports a `$Default` that spells out the value each option takes when it is left out. `IsFalse`, `IsBoolean`, `IsBigintLiteral`, `IsObject` and 46 others gained one; `IsNotFunction.$Default` now includes `$Exact.Default`.
- d0a868b: The type predicates distribute over a union by default.
  
  A 7.x predicate checked a union as a whole, so a union with any member that failed answered `false`.
  A v8 predicate checks each member and combines the answers. A union whose members pass and fail now answers `boolean`:
  
  ```ts
  type R = IsString<'a' | 1> // 7.x: false, 8.0: boolean
  type R = IsTrue<boolean> // 7.x: false, 8.0: boolean
  type R = IsNotString<'a' | 1> // 7.x: true,  8.0: boolean
  ```
  
  The filter form keeps the members that pass. `IsString<'a' | 1, { selection: 'filter' }>` is `'a'`, where the 7.x `StringType<'a' | 1>` was `never`.
  
  This applies to `IsArray`, `IsBigint`, `IsBoolean`, `IsFalse`, `IsFunction`, `IsInteger`, `IsNull`, `IsNumber`, `IsNumeric`, `IsObject`, `IsString`, `IsSymbol`, `IsTrue`, `IsTuple`, `IsUndefined`, `IsVoid`, and the `IsNot*` negation of each.
  `IsPositive`, `IsNegative`, `IsNotPositive` and `IsNotNegative` already distributed in 7.x and do not change.
  
  A result tested with `extends true` behaves as before, because `boolean` does not extend `true`.
  A result tested with `extends false`, or compared with `IsEqual`, changes.
  
  Migration: pass `{ distributive: false }` to keep the 7.x result.
  
  ```ts
  type R = IsString<'a' | 1, { distributive: false }> // false
  type R = IsString<'a' | 1, { distributive: false; selection: 'filter' }> // never
  ```
  
  See [Predicates distribute over unions](https://cyberuni.github.io/type-plus/guides/migrating-to-v8/#predicates-distribute-over-unions) in the migration guide.
- 3ea3bb4: Remove the top-level `Partial`, `Required`, `Pick` and `Omit` (#740).
  
  **Breaking.** They shadowed the TypeScript built-ins of the same name while meaning something else,
  and were deprecated aliases of the `ObjectPlus` forms. Replace each one:
  
  | Removed | Replacement |
  | --- | --- |
  | `Partial<T>` | `ObjectPlus.Partial<T>` |
  | `Required<T>` | `ObjectPlus.Required<T>` |
  | `Pick<T, K>` | `ObjectPlus.Pick<T, K>` |
  | `Omit<T, K>` | `ObjectPlus.Omit<T, K>` |
  
  Import the namespace with `import type { ObjectPlus } from 'type-plus'`.
  
  Do not just delete the import: the file then compiles against the built-in, which differs in the
  cases the `ObjectPlus` TSDoc lists. `Required` also strips `undefined` from required properties,
  `Pick` and `Omit` distribute over a union `T`, and `Partial` adds `| undefined` under
  `exactOptionalPropertyTypes`.
- a0dfb87: Remove the deprecated exports before 8.0 GA (#722).
  
  **Breaking.** Each name below is gone from the package. Replace it as shown:
  
  | Removed | Replacement |
  | --- | --- |
  | `Concat<A, B>`, `ArrayPlus.Concat<A, B>` | the spread tuple `[...A, ...B]` |
  | `KeepMatch<A, C>` | `Filter<A, C>` |
  | `MapToProp<A, P>` | `IntersectOfProps<A, P>` |
  | `PropUnion<A, P>` | `UnionOfProps<A, P>` |
  | `PartialExcept<T, U>` | `PartialOmit<T, U>` |
  | `Except<T, K>` | `ObjectPlus.Omit<T, K>` |
  | `KeysOfOptional<T>` | `OptionalKeys<T>` for the optional keys, `keyof T` for the key union |
  | `PromiseValue<P>` | the built-in `Awaited<P>` |
  | `EitherAnd<A, B, C, D>` | `EitherOrBoth<A, B, C, D>` |
  | `NoInfer<T>` | TypeScript's built-in `NoInfer<T>` (TS 5.4+) |
  | `Failed<Msg>`, `FailedT<Msg, T>` | `$Error<Msg>` |
  | `B` namespace | `Bit` (`B.And` → `Bit.And`) |
  | `NumberPlus` namespace | `NumericPlus`, plus the top-level `IsNumber` and `IsNotNumber` |
  | `reduceKey()` | `reduceByKey()` |
  | `unpartial()` | import `unpartial` from the `unpartial` package |
  | `assertType()` and its members | `testType` for type-level checks, `x satisfies T` for compile-time assignability, `isType()` or a type guard for runtime narrowing |
  | `isConstructor()` | none; it passed any function callable with `new` |
  | `drop()` | none; the `DropMatch` type stays |
  
  `testType.Failed` is a different type and stays.
  
  `required()` and `requiredDeep()`, also re-exported from the `unpartial` package, stay. They now have
  TSDoc and a spec: `required()` merges shallowly and lets a later `undefined` overwrite, while
  `requiredDeep()` merges nested objects and keeps the earlier value over a later `undefined`.
- dce951c: Remove `canAssign()` and the one-argument `isType<T>(v)`. Neither checked anything at runtime.
  `testType` is the testing API for types; in code, use `satisfies`.
  
  | Removed | In a test | In code |
  | --- | --- | --- |
  | `canAssign<T>()(v)` | `testType.canAssign<typeof v, T>(true)` | `v satisfies T` |
  | `canAssign<T>(false)(v)` | `testType.canAssign<typeof v, T>(false)` | |
  | `isType<T>(v)` | `testType.canAssign<typeof v, T>(true)` | `v satisfies T` |
  
  `isType(subject, validator)` is a runtime type guard and stays.
- d6216bd: Remove `$SelectInvert` and `$SelectInvertStrict`, and export `$Void`.
  
  `$SelectInvert` and `$SelectInvertStrict` were an older generation of the options convention.
  `IsNotNumeric`, `IsNotFunction` and `IsNotStrictFunction` now build on `$Special` and
  `NotAssignable.$`, like the other `IsNot*` predicates. Their results do not change.
  `IsNotNumeric.$` and `IsNotFunction.$` are new type utils that skip the special-type checks.
  `IsNotNumeric.$Branch` and `IsNotFunction.$Branch` now take an optional `$O`, like their siblings.
  
  **Breaking** only for code that imports `$SelectInvert` or `$SelectInvertStrict`.
  Use `NotAssignable.$` inside `$Special` instead, as `IsNotNumeric` does.
  
  `$Void` is now exported. It already appeared in public constraints such as `IsObject.$Options`,
  but consumers could not name it.
  
  The docs now agree with the code on the default: `$O` defaults to `{}`, so a plain call such as
  `IsObject<T>` returns `true` or `false`. Pass `X.$Branch` when you compose predicates. The
  `$Selection` docs no longer call `$Branch` the recommended default. Examples that used the removed
  `$SelectionBranch` and `$SelectionPredicate` names now use `X.$Branch` and `$Selection.Branch`.
  `IsAnyOrNever` now defaults `$O` to `{}` like the other predicates, instead of
  `$Selection.Predicate`. Plain calls return the same `true`/`false`. The change also fixes
  `{ selection: 'filter' }`: `IsAnyOrNever<never, { selection: 'filter' }>` now returns `never`.
  Its examples now show the real `true`/`false` results.
  
  Closes [#688](https://github.com/cyberuni/type-plus/issues/688).
- fa3708a: Reject unknown option keys.
  
  Every type that takes an options parameter `$O` now constrains it with `$StrictOptions<$O, X.$Options>`.
  A misspelled key used to compile whenever a valid key sat next to it. It is now an error that names the key and, for a prefix match, suggests the valid one:
  
  ```ts
  type R = IsObject<{}, { distributive: false; exactt: true }>
  // Type 'true' is not assignable to type '"'exactt' is not a valid option. Did you mean 'exact'?"'.
  
  type R = IsNever<1, { distributive: false; $else: 'E' }>
  // Type 'false' is not assignable to type '"'distributive' is not a valid option"'.
  ```
  
  `IsNever`, `IsNotNever`, `IsUnknown`, `IsNotUnknown`, `IsNotFunction`, `IsNotNumeric` and `IsNotStrictFunction` already resolved a `$void` branch,
  but their `$Options` did not declare it. They declare `$void` now, so `IsNever<void, { $void: 'V' }>` stays accepted and answers `'V'`.
  
  `testType` rejects unknown keys the same way.
  
  New exports:
  
  - `$StrictOptions<$O, A>`: the constraint, for your own types.
  - `$ForwardOptions<$O, A, K>`: narrows a generic wrapper's `$O` to the keys `A` accepts, so the wrapper can pass it on.
  - `$ErrorMessage<M>`: the message string type the constraint reports through.
  
  **Breaking** for a generic type that passes its own `$O` to a type-plus type:
  
  ```ts
  type Mine<T, $O extends IsObject.$Options = {}> = IsObject<T, $O>
  // error TS2344: Type '$O' does not satisfy the constraint '$StrictOptions<$O, $Options>'.
  ```
  
  Repeat the strict constraint when your type takes the same options,
  or forward through `$ForwardOptions` when it takes its own:
  
  ```ts
  type Mine<T, $O extends $StrictOptions<$O, IsObject.$Options> = {}> = IsObject<T, $O>
  
  type Yours<T, $O extends $StrictOptions<$O, Yours.$Options> = {}> =
  	IsObject<T, $ForwardOptions<$O, IsObject.$Options>>
  ```
  
  Do not narrow with `$O extends $StrictOptions<$O, IsObject.$Options> ? IsObject<T, $O> : never` in a type with options of its own:
  it answers `never` whenever one of those options is passed.
  
  The constraint costs about 3 type instantiations per use without options and about 15 with options.
  See the [migration guide](https://cyberuni.github.io/type-plus/guides/strict-options/).
  
  Refs [#689](https://github.com/cyberuni/type-plus/issues/689).
  Closes [#685](https://github.com/cyberuni/type-plus/issues/685).
- 39b0941: Move the last positional `Then`/`Else` types onto the `$Options` object (#665).
  
  `If`, `HasKey`, `IsOptionalKey`, `IsUnion`, `ArrayPlus.IsIndexOutOfBound` and
  `StringPlus.Includes` were the remaining branching types taking their two
  outcomes as positional type parameters. They now take `$O`, like the rest of
  the `IsXXX` family, which also gives them `{ selection: 'filter' }` and the
  `$Branch` selectors for free.
  
  Following #661, the positional parameters are replaced in place rather than
  kept alongside the options object: position 3 cannot hold either a `Then` or an
  options object without guessing which one a caller meant.
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `If<Condition, Then, Else>` | `If<Condition, { $then: Then; $else: Else }>` |
  | `HasKey<T, K, Then, Else>` | `HasKey<T, K, { $then: Then; $else: Else }>` |
  | `IsOptionalKey<T, K, Then, Else>` | `IsOptionalKey<T, K, { $then: Then; $else: Else }>` |
  | `IsUnion<T, Then, Else>` | `IsUnion<T, { $then: Then; $else: Else }>` |
  | `UnionType<T>` | `IsUnion<T, { selection: 'filter' }>` |
  | `UnionType<T, Then, Else>` | `IsUnion<T, { $then: Then; $else: Else }>` |
  | `IsIndexOutOfBound<A, N, Then, Else>` | `IsIndexOutOfBound<A, N, { $then: Then; $else: Else }>` |
  | `StringPlus.Includes<S, Search, Then, Else>` | `StringPlus.Includes<S, Search, { $then: Then; $else: Else }>` |
  
  `UnionType` is removed rather than migrated. It defaulted to
  `Then = T, Else = never`, which is filter semantics, and `$O` spells that
  natively — so the `UnionType` / `IsUnion` pair collapses into one type plus an
  option, the same collapse #659 applied to the `LooseArrayType` family.
  
  The default call form of every type is unchanged: `IsUnion<T>` is still
  `true`/`false`, `IsIndexOutOfBound<A, N>` is still `true`/`false`.
  
  The filter subject is the value being checked, which for the two key
  predicates is the key rather than the record. That makes the filter form a key
  selection: `IsOptionalKey<T, keyof T, { selection: 'filter' }>` is
  `OptionalKeys<T>`.
  
  `StringIncludes` keeps its positional `Then`/`Else`. It is the low-level string
  check that `StringPlus.Includes` is built on, and was not part of #665's sweep.
- c130e2e: Give the transforms the options convention the predicates use.
  
  Every transform that took options or a positional fallback now takes one last type parameter
  `$O extends $StrictOptions<$O, X.$Options> = {}`.
  Its namespace declares the keys in `X.$Options` and their defaults in `X.$Default`,
  and an unknown key is an error that names the key.
  A `$`-prefixed key names what the type returns in one case.
  The convention is written up in the [Options reference](https://cyberuni.github.io/type-plus/reference/options/).
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `Head<T, { caseEmptyTuple: X }>`, same for `Last`, `DropFirst`, `DropLast` | `Head<T, { $emptyTuple: X }>` |
  | `IndexAt<A, N, { caseEmptyTuple, caseUpperBound, caseLowerBound }>` | `IndexAt<A, N, { $emptyTuple, $upperBound, $lowerBound }>` |
  | `Add<A, B, Fail>`, and the same third parameter on `Subtract`, `Multiply`, `GreaterThan`, `Max` | `Add<A, B, { $fail: Fail }>` |
  | `Abs<N, Fail>`, `StringToNumber<S, Fail>`, `StringToBigint<S, Fail>`, `StringToNumeric<S, Fail>` | `Abs<N, { $fail: Fail }>` |
  | `At<A, N, Fail>`, `ArrayPlus.At<A, N, Fail>` | `At<A, N, { $fail: Fail }>` |
  | `CreateTuple<L, T, Fail>` | `CreateTuple<L, T, { $fail: Fail }>` |
  | `Exclude<T, U, R>` | `Exclude<T, U, { $excluded: R }>` |
  | `NotUnknownOr<T, Else>` | `NotUnknownOr<T, { $unknown: Else }>` |
  | `ObjectPlus.Merge<A, B, Options>` | `ObjectPlus.Merge<A, B>`; the parameter was never honored |
  | `TypePlusOptions.NotArray` | removed; declare `$notArray?: unknown` on your own `$Options` |
  | `X.Options`, `X.DefaultOptions` on `Head`, `Last`, `FindFirst`, `DropFirst`, `DropLast`, `CommonPropKeys` (top-level, `ArrayPlus`, `TuplePlus`), `Box`, `ArrayPlus.Find`, `ArrayPlus.Filter`, `ArrayPlus.IndexAt`, `ArrayPlus.ElementMatch`, `TuplePlus.Find` | `X.$Options`, `X.$Default` |
  
  The `$never`, `$array`, `$tuple`, `$notArray`, `$notBoxable`, `$notMatch`, `$widen`, `$unionNotMatch` and `widen` keys keep their names.
  
  `StringIncludes` keeps its positional `Then` and `Else`; `StringPlus.Includes` is the one with options.
  
  Two fixes ride along:
  the top-level `CommonPropKeys` now honors `$never` for an array input, and
  `StringToNumber` passes `$fail` through when it strips trailing zeros.
  
  A new `$Fail` namespace (`$Fail.$Options`, `$Fail.$Default`) gives a custom transform the `$fail` key.

### Minor Changes

- 83b78ad: Add `ArrayPlus.Join`, the type-level `Array.prototype.join`. It joins a tuple into a string and is the inverse of `StringPlus.Split`.
  
  ```ts
  type R = ArrayPlus.Join<['a', 'b', 'c']> // 'a,b,c'
  type R = ArrayPlus.Join<['a', 'b', 'c'], '/'> // 'a/b/c'
  ```
- 5a7f0b6: Add `assertType(subject, validator, message?)`, the throwing counterpart of `isType()` for pre- and post-conditions.
  It throws a `TypeError` unless `validator` passes, and narrows `subject` to `T` after the call.
  
  ```ts
  assertType<string>(value, (v) => typeof v === 'string', 'value must be a string')
  value // string
  ```
  
  The validator is required. Unlike the `assertType` removed earlier in 8.0, it has no no-validator overload and no `isX` members.
- e707593: Add `ObjectPlus.Partial`, `ObjectPlus.Required`, `ObjectPlus.Pick` and `ObjectPlus.Omit`, which replace
  the top-level `Partial`, `Required`, `Pick` and `Omit` (#719). The top-level names are removed in 8.0.0
  (#740).
  
  The top-level names shadow the TypeScript built-ins of the same name, but they mean something else.
  An editor's auto-import can bring one in, and from then on every use of that name in the file
  switches meaning without an error:
  
  - `Required` also strips `undefined` from properties that were already required:
    `{ b: string | undefined }` becomes `{ b: string }`. The built-in only removes the `?`.
  - `Pick` and `Omit` distribute over a union `T` and accept the keys of any member. The built-ins work
    on the keys every member shares, so `Omit<{ k: 'x'; x: 1 } | { k: 'y'; y: 2 }, 'k'>` is
    `{ x: 1 } | { y: 2 }` here and `{}` with the built-in.
  - `Partial` adds `| undefined` to each property. It differs from the built-in only under
    `exactOptionalPropertyTypes`.
  
  In the `ObjectPlus` namespace they no longer shadow anything. Each type's TSDoc names its
  difference from the built-in.
  
  `Exclude` keeps its top-level name. With two arguments it is identical to the built-in, so shadowing
  it changes nothing; `$O['$excluded']` only adds behavior.
  
  Migration:
  
  | Before | After |
  | --- | --- |
  | `import type { Pick } from 'type-plus'` | `import type { ObjectPlus } from 'type-plus'`, then `ObjectPlus.Pick<T, K>` |
  | `Omit<T, K>` from `type-plus` | `ObjectPlus.Omit<T, K>` |
  | `Partial<T>` from `type-plus` | `ObjectPlus.Partial<T>` |
  | `Required<T>` from `type-plus` | `ObjectPlus.Required<T>` |
  
  Do not just delete the import: the file then compiles against the built-in, which gives different
  results in the cases above.
- 2a0189e: Add `Divide`, `A / B` on `number` and `bigint` literals, also available as `MathPlus.Divide`.
  
  A result that does not terminate is truncated toward zero to `precision` fractional digits, 16 by default: `Divide<1, 3>` is `0.3333333333333333`, the same literal as the runtime `1 / 3`.
  Set another precision with `Divide<2, 3, { precision: 2 }>` (`0.66`).
  When either input is a `bigint`, `Divide` is `Quotient`, since a `bigint` has no fractional values: `Divide<7n, 2n>` is `3n`.
  A zero divisor resolves to `$fail` (`never` by default), as in `Quotient`.
- 1ce1275: Accept a type function (`$Fn`) as the criteria of `FindLast` (and `ArrayPlus.FindLast`), as `FindFirst` and `Find` already do.
  
  With a type function, a union entry is matched one member at a time, and for an array the matching element types come back with `| undefined`:
  
  ```ts
  type R = FindLast<[1, 'x', { a: 1 }, 2], IsObject.$Fn> // { a: 1 }
  type R = FindLast<Array<1 | { a: 1 }>, IsObject.$Fn> // { a: 1 } | undefined
  ```
  
  This gives `FindLast` the strict mode that every other type taking a `Criteria` now has through `Equal.$Fn<X>`, which matches an entry exactly and does not widen (#298):
  
  ```ts
  type R = FindLast<[1, 2, 3], number> // 3
  type R = FindLast<[1, 2, 3], Equal.$Fn<number>> // never
  ```
- 3dc7533: Add `IsNotAnyOrNever`, the negation of `IsAnyOrNever` (#749):
  
  ```ts
  type R = IsNotAnyOrNever<any> // false
  type R = IsNotAnyOrNever<never> // false
  type R = IsNotAnyOrNever<1> // true
  ```
- 02b7ab7: Rename `JSONTypes`, `JSONPrimitive`, `JSONObject` and `JSONArray` to `JsonTypes`, `JsonPrimitive`, `JsonObject` and `JsonArray`.
  
  `type-plus` title-cases acronyms (`IsBigint`, `StringToBigint`), and the JSON types were the exception.
  The old names remain as deprecated aliases of the same types and will be removed in 9.0.
  
  Migration: replace `JSONTypes` with `JsonTypes`, and so on for the other three.
- f4939f9: Add `testType.defer` and `testType.assert` for deferred type testing.
  
  A `testType.*` check asserts immediately: the expectation is an argument, so
  the failure is reported where the check is written. That makes a check
  impossible to extract into a reusable helper — the helper body is checked once,
  against type parameters that are not yet resolved, so nothing there can pass or
  fail.
  
  `testType.defer.*` takes no argument and returns the result as a type instead.
  A helper returns the results it collected, and `testType.assert()` checks them
  at the call site, where the type parameters are resolved:
  
  ```ts
  function testMyType<T>() {
  	return [testType.defer.string<T>(), testType.defer.not.never<T>()]
  }
  
  it('blah', () => { testType.assert(testMyType<'a'>()) }) // passes
  it('bruh', () => { testType.assert(testMyType<1>()) })   // fails here
  ```
  
  `testType.assert()` accepts results in any shape a helper returns — a single
  result, an array, an object, or any nesting of those. `testType.defer.not.*` is
  the deferred form of passing `false`. Deferred checks take the same options as
  their immediate counterparts, in the same position and merged over the same
  defaults. Every check has a deferred form except `inspect`, which is a
  development aid rather than a check.
  
  A failing check resolves to `testType.Failed<Check, Actual, Expected>` rather
  than a bare `false`, so the compiler error names the check that failed and the
  types it compared.
- f52a747: Add `LessThan`, `GreaterThanOrEqual`, `LessThanOrEqual` and `Min`, and the matching `MathPlus` members.
  
  They compare `number` literals and share the limits of `GreaterThan`: `bigint`, the wide `number`, and a fractional pair whose difference is a whole number resolve to `$fail` (`never` by default).
  `GreaterThanOrEqual` and `LessThanOrEqual` return that `$fail` value as is, not negated, and are `true` for two identical `number` literals, including fractional ones such as `GreaterThanOrEqual<1.5, 1.5>`.
  
  There is no `MathPlus.ToPositive`: `Abs` is that type.
- af5a29a: Tidy the namespace surface. Nothing is removed; the losing names are deprecated and will go in a
  later major.
  
  - `Bit` is the one name for the bit namespace. `B` is deprecated: it is the name type parameters are
    most often given (`And<A, B>`), so a type parameter `B` shadows the namespace inside any generic that
    declares one. Replace `B.And` with `Bit.And`.
  - `NumberPlus` is deprecated in favor of `NumericPlus`. It held the same members plus `IsNumber` and
    `IsNotNumber`, which are on the top level. Replace `NumberPlus.IsInteger` with
    `NumericPlus.IsInteger`, and `NumberPlus.IsNumber` with `IsNumber`.
  - `MathPlus` now holds every math type: `Abs`, `GreaterThan` and `Max` join `Add`, `Decrement`,
    `Increment`, `Multiply`, `Subtract` and `ToNegative`.
  - `KeepMatch`, `PropUnion` and `MapToProp` are deprecated. Use `Filter`, `UnionOfProps` and
    `IntersectOfProps`, the same types under their primary names.
  - The `ArrayPlus` and `TuplePlus` TSDoc now lists what each namespace exports.
- 9e7d076: Add the missing negations of the predicates:
  `IsNotUnion`, `IsNotLiteral`, `IsNotOptionalKey`, `IsNotEmptyObject`, `IsNotRecord`,
  `HasNoKey`, `HasNoNull`, `HasNoUndefined` and `HasNoVoid`.
  
  Each one inverts its positive form, keeps the same rules, and has the same `$Options`, `$Default`, `$Branch` and `.$Fn` surface
  (`IsNotLiteral` has no `.$Fn`, because `IsLiteral` has none).
  The filter form keeps the input that fails the positive check:
  
  ```ts
  type R = IsNotUnion<number, { selection: 'filter' }> // number
  type R = HasNoNull<1 | 2, { selection: 'filter' }> // 1 | 2
  type R = HasNoKey<{ a: 1; b: 2 }, 'a' | 'c', { selection: 'filter' }> // 'c'
  ```
  
  For a predicate without a counterpart, such as `IsDisjoint`, negate its type function with `$Fn.Not`.
  
  This change is not breaking: it only adds exports.
- 5f1ff23: Deprecate `NotExtendable`, `IsExtend` and `IsNotExtend`, completing the group
  `Extendable` already belonged to. Nothing is removed and no behavior changes;
  each type now names its replacement.
  
  | Deprecated | Use instead |
  | --- | --- |
  | `IsExtend<A, B, Then, Else>` | `Assignable.$<A, B, { $then: Then; $else: Else }>` |
  | `IsNotExtend<A, B, Then, Else>` | `NotAssignable.$<A, B, { $then: Then; $else: Else }>` |
  | `Extendable<A, B>` | `Assignable.$<A, B, { selection: 'filter' }>` |
  | `NotExtendable<A, B>` | `NotAssignable.$<A, B, { selection: 'filter' }>` |
  
  `#665` names the replacement as `$Assignable`, which does not exist. The `$`
  type util hanging off `Assignable` and `NotAssignable` is the equivalent, and
  the mapping above is pinned by compiled assertions in
  `src/predicates/predicates_docs.spec.ts` rather than asserted.
  
  ⚠️ Migrating to plain `Assignable`/`NotAssignable` instead of the `$` member is
  **not** a rename. The plain types special-case `any`, `never` and `unknown`, so
  three inputs change answer:
  
  ```ts
  IsExtend<any, number> // boolean
  Assignable<any, number> // true
  Assignable.$<any, number, {}> // boolean -- the equivalent
  ```
  
  `Assignable.$` also requires its options argument explicitly (`{}` at minimum),
  and supports `{ distributive: false }`, which the deprecated four cannot
  express.
- cf966e7: Add `.$Fn` to every one-input predicate, so each of them can be passed to `Filter`, `Find`, `Some` and `DropMatch`.
  
  The special-type, primitive, numeric and structure predicates (`IsAny` … `IsUnion`), `HasNull`, `HasUndefined`, `HasVoid`, and every `IsNot…` counterpart, including `IsNotObject`, now expose `.$Fn<$O>`, the same shape as `IsObject.$Fn`:
  
  ```ts
  type R = TuplePlus.Filter<[1, 'a', 2.5], IsInteger.$Fn> // [1]
  type R = $Fn.Apply<IsNotString.$Fn, 1> // true
  ```
  
  Prefer `IsNotX.$Fn` over `$Fn.Not<IsX.$Fn>`: it costs about 110 fewer instantiations per `Filter` call on a 10-entry tuple (TypeScript 6.0).
- 75a74e0: Add `If.$Fn` and `ArrayPlus.IsIndexOutOfBound.$Fn`, so both can be passed to `Filter`, `Find`, `Some` and `DropMatch`.
  
  `If.$Fn` sends an input that is not a `boolean` to `$else`.
  `ArrayPlus.IsIndexOutOfBound.$Fn<A>` fixes the array and takes the index as its input; an input that is not a `number` goes to `$else`.
- fe284e2: Add `Quotient` and `Remainder`, integer division on `number` and `bigint` literals, also available as `MathPlus.Quotient` and `MathPlus.Remainder`.
  
  `Quotient<-7, 2>` is `-3`: it truncates toward zero, as `bigint` division does at runtime.
  `Remainder<-7, 2>` is `-1`: it takes the sign of the dividend, as `%` does.
  A fractional input or a zero divisor resolves to `$fail` (`never` by default).
- df9c7fc: Align `RequiredPick` and `RequiredExcept` with `PartialPick` and `PartialOmit` (#739).
  
  - Add `RequiredOmit<T, U>`, and deprecate `RequiredExcept<T, U>` as an alias of it. `Omit` names the
    complement, as in `PartialOmit`.
  - `RequiredPick` and `RequiredOmit` now constrain `U` to `UnionKeys<T>` instead of `keyof T`, so `U`
    may name a key of any member of a union `T`.
  - Both now distribute over a union `T`. This changes the result for a union input:
  
    ```ts
    type U = { k: 'x'; a?: 1 } | { k: 'y'; a?: 2; b?: 3 }
  
    type R = RequiredPick<U, 'a'>
    // before: { a: 1 | 2 } & { k: 'x' | 'y' }
    // after:  ({ k: 'x' } & { a: 1 }) | ({ k: 'y'; b?: 3 } & { a: 2 })
    ```
  
    For a non-union `T`, the result has the same properties as before.
- 9c1ae45: Add `$Options`, `$Default` and `$Branch` to `HasNull`, `HasUndefined`, `HasVoid` and `IsAnyOrNever`, like the other predicates.
  
  Their option errors now name `$Options`, as every other predicate's do, instead of `Options`. `HasNull.$Branch`, which the `HasNull` docs already used, now exists.
- e7ad7e3: Add `Slice<A, Start, End>`, also available as `ArrayPlus.Slice`: the type level `Array.prototype.slice()`.
  
  It gets the section of an array or tuple from `Start` up to, but not including, `End`, with negative indices and out-of-bound clamping as `slice()` does: `Slice<[1, 2, 3], -2>` is `[2, 3]`.
- 92fb5ad: Add `testType.has*` for asserting union membership.
  
  `testType.undefined<T>()` asks whether `T` *is* `undefined`. There was no way
  to ask whether `T` *contains* `undefined`, which is the common shape when a
  value is optional:
  
  ```ts
  type R = number | undefined
  
  testType.hasUndefined<R>(true)
  ```
  
  Three assertions are added — `hasUndefined`, `hasNull` and `hasVoid` — backed
  by the `HasUndefined`, `HasNull` and `HasVoid` predicates. `HasUndefined`
  already existed; `HasNull` and `HasVoid` are new and are exported alongside it.
  
  All three distribute over the union explicitly, checking each branch on its
  own before folding the branches back into a single answer. `HasUndefined`
  keeps the results it had; the explicit distribution matters for `HasVoid`,
  because `IsVoid<number | undefined>` widens to `boolean` and would otherwise
  report `number | undefined` as containing `void`.
  
  The `has*` methods take no options type parameter, alongside `any`, `unknown`,
  `never` and `equal`: `distributive` is what the check is made of, and none of
  `undefined`, `null` or `void` has a literal subtype for `exact` to narrow. Note
  that `has*` is not the same as passing `{ distributive: true }` to the plain
  check — distribution widens the result to `boolean`, which accepts both `true`
  and `false` and so asserts nothing, while `has*` folds the branches back into a
  single answer.
  
  Each also has a deferred form — `testType.defer.hasUndefined<T>()` and
  `testType.defer.not.hasNull<T>()` — keeping the rule that every `testType`
  check but `inspect` mirrors into `testType.defer`.
  
  There is no `hasAny`, `hasUnknown` or `hasNever`. A union absorbs those types,
  so they can never be one branch among several, and `testType.any`,
  `testType.unknown` and `testType.never` already answer the question.
- 7051adc: Add the type-level forms of more `String.prototype` methods to `StringPlus`:
  
  - `StringPlus.StartsWith` and `StringPlus.EndsWith`: predicates shaped like `StringPlus.Includes`, with `$then`/`$else`, `selection: 'filter'` and the `$Branch` selectors.
  - `StringPlus.Replace` and `StringPlus.ReplaceAll`: replace the first or every occurrence of a string pattern.
  
  ```ts
  type R = StringPlus.StartsWith<'abc', 'ab'> // true
  type R = StringPlus.ReplaceAll<'a.b.c', '.', '/'> // 'a/b/c'
  ```
- e5d3af3: Add `testType.callableWith` and `testType.constructibleWith`, which check that a function can be called, or a class constructed with `new`, with a list of argument types.
  The check passes when one of the overloads accepts the arguments, which `equal` on `Parameters<F>` cannot express because it keeps only the last overload.
  
  ```ts
  function f(value: string): string
  function f(value: number, radix: number): string
  
  testType.callableWith<typeof f, [string]>(true)
  testType.callableWith<typeof f, [number]>(false)
  testType.constructibleWith<DateConstructor, [number, number]>(true)
  ```
  
  Both are also available on `testType.of(value)` and `testType.defer`.
- 057081a: Name the check, the actual type and the expected type when an immediate `testType` check fails.
  
  `testType.equal<string, number>(true)` failed with `Argument of type 'true' is not assignable to parameter of type 'false'`.
  It now fails with `... parameter of type 'false | Failed<"equal", string, number>'`, the same `testType.Failed` a `testType.defer` check reports.
  Checks are called the same way. The new `testType.Expectation` type is the `expected` parameter of every immediate check, including `testType.property`, `testType.callableWith`, `testType.constructibleWith` and the checks `testType.of(value)` returns.
- 8c2e329: Add `parameters`, `returns` and `resolves` to `testType.Subject`, so `testType.of(value)` can check a function's parameters, its return type, or what a promise resolves to with any `testType` check.
  
  ```ts
  testType.of((a: number) => String(a)).parameters.equal<[a: number]>(true)
  testType.of((a: number) => String(a)).returns.equal<string>(true)
  testType.of(async () => 1).returns.resolves.equal<number>(true)
  ```
  
  On a subject that is not a function (or not a `PromiseLike` for `resolves`), the member is a `testType.Failed` with no checks, so a check on it fails to compile.
- 3f63493: Add `testType.of(value)`, which checks the type of a value without naming a variable and writing `typeof`.
  It returns a `testType.Subject<T>` holding every `testType` check with the subject bound to the type of `value`.
  
  ```ts
  testType.of([1, 2].map(String)).equal<string[]>(true)
  testType.of('a' as const).string<{ exact: true }>(false)
  ```
  
  An inline literal widens as in any generic call, so write `as const` to keep it narrow.
- 58c425b: Add `testType.property<T, K>(expected)`, which checks that type `T` has the key `K`.
  It is `testType.true<HasKey<T, K>>(expected)` under a name, with a deferred form and a `testType.of(value).property<K>()` counterpart.
  
  ```ts
  testType.property<{ a?: 1 }, 'a'>(true)
  testType.property<{ a: 1 }, 'a' | 'b'>(false) // every key in `K` must be present
  testType.of({ a: 1 }).property<'a'>(true)
  ```
- c87ca35: `testType` type checks accept options.
  
  Each check now takes an optional second type parameter carrying the behavioral
  options of the `IsXXX` type behind it — `testType.$Options` is
  `{ distributive?: boolean; exact?: boolean }`. `canAssign` and
  `strictCanAssign` take it as their third and accept `distributive` only.
  
  ```ts
  testType.string<'a', { exact: true }>(false)
  testType.array<[string], { exact: false }>(true)
  testType.string<'a' | 1, { distributive: true }>(true)
  testType.strictCanAssign<number | string, number, { distributive: true }>(true)
  ```
  
  Options are merged over each method's own defaults, so the existing
  no-options call form keeps the behavior it has always had. The parameter
  defaults to `{}` and sits after the type under test, so inference at existing
  call sites is unchanged — the whole suite type-checks unmodified on TypeScript
  5.4 through 7.
  
  `any`, `unknown`, `never` and `equal` take no options — none of the types
  behind them has a distributive or exact dimension. A new guide,
  [Migrating from Then/Else to $Options][migration], documents how that older
  signature maps onto `$O` and which types have yet to move.
  
  [migration]: https://cyberuni.github.io/type-plus/guides/migrating-then-else-to-options/
- cbab0f0: Add `.$Fn` to the two-input predicates `Assignable`, `NotAssignable`, `Equal`, `HasKey` and `IsOptionalKey`.
  
  A type function has one input, so the entry being checked is the function's input and the other input is fixed as `.$Fn`'s first type parameter, ahead of the options:
  
  ```ts
  type R = TuplePlus.Filter<[1, number, 1], Equal.$Fn<1>> // [1, 1]
  type R = TuplePlus.Find<[string, 1], Assignable.$Fn<number>> // 1
  type R = TuplePlus.Filter<[{ a: 1 }, {}], HasKey.$Fn<'a'>> // [{ a: 1 }]
  ```
  
  `Equal.$Fn<X>` gives `Filter`, `Find` and `DropMatch` an exact match, which is what `Some`'s `'strict'` mode does.
- cca9408: Let the collection types take type-plus predicates as type functions.
  
  `$Fn` is a type function and `$Fn.Apply<F, A>` calls it.
  `TuplePlus.Filter`, `TuplePlus.Find`, `ArrayPlus.Find`, `Some`, `DropMatch` (and `TuplePlus.DropMatch`, `ArrayPlus.DropMatch`) accept either a plain type, matched with `extends` as before, or a `$Fn`, which matches when it returns `true`.
  `IsObject.$Fn<$O>` is `IsObject` as a type function with its options applied, and `$Fn.Not<F>` negates one.
  
  ```ts
  type R = TuplePlus.Filter<[1, { a: 1 }, 'x', object], IsObject.$Fn<{ exact: true }>> // [object]
  type R = TuplePlus.Filter<[1, { a: 1 }, 'x', object], $Fn.Not<IsObject.$Fn>> // [1, 'x']
  ```
  
  A plain type costs about 10 more instantiations per `Filter` call on a 10-entry tuple (TypeScript 6.0, 100 distinct inputs).
  Calling a `$Fn` costs about 6 per entry on top of the predicate itself.

### Patch Changes

- b95ea3b: Accept a type function (`$Fn`) in `ArrayPlus.Filter`, and so in `Filter` and `KeepMatch` on an array.
  
  `Filter<Array<1 | { a: 1 }>, IsObject.$Fn>` returned `never[]`, because `ArrayPlus.Filter` compared the element type against the function with `extends`.
  It now keeps the members of the element type that the function returns `true` for (`Array<{ a: 1 }>`), and returns `never[]` when the function matches none of them.
- 3bcc45a: Document that `NumericToString` is the inverse of `StringToNumber`, `StringToBigint` and `StringToNumeric` alike, so the casts need no `NumberToString` or `BigintToString`.
  `StringToNumber` and `StringToBigint` now say which strings they reject and point to `StringToNumeric` and `NumericToString`.
- e6a3001: Fix `Merge` and `ObjectPlus.Merge` dropping `readonly` when the two types are disjoint.
  
  `{ ...a, ...b }` copies property values onto a fresh object, so the result is always
  writable. The disjoint fast path returned `A & B` unchanged, which kept `readonly` from
  either side. Because a get-only accessor is a `readonly` property, that made a getter
  merge in as a read-only property instead of a plain data property:
  
  ```ts
  type R = Merge<{ get config(): ResolvedConfig }, { a: string }>
  // was: { readonly config: ResolvedConfig } & { a: string }
  // now: { config: ResolvedConfig; a: string }
  ```
  
  Closes [#598](https://github.com/unional/type-plus/issues/598).
- 10f7636: Keep the `?` and `readonly` modifiers of `A` in `LeftJoin`.
  
  `LeftJoin<{ a?: number; b?: string }, { b: boolean }>` returned `{ a: number; b: boolean }`: the properties carried over from `A` lost their modifiers.
  It now returns `{ a?: number; b: boolean }`, and a `readonly` property of `A` stays `readonly`.
  On a key that both `A` and `B` declare, `B` still wins the type and the modifiers.
- af380ad: Remove the unreferenced half of the legacy `src/**/readme.md` documentation
  tree, and the stale root `info.md`.
  
  These are v6/v7-era pages documenting an API that no longer exists — for
  example `src/numeric/readme.md` still described `Positive<T>`, `Negative<T>`,
  `Integer<T>`, `IsWhole<T>` and a `NumericType<T, Then, Else>` signature, none
  of which the package exports any more. `src` is listed in `files`, so they were
  shipping in the tarball; 13 of the 33 are gone from it now.
  
  Nothing was lost. The explanation that only lived in these pages was ported to
  the documentation site first: branch-option composition, `$Special`, `$Error` /
  `$InferError` and the `$Type` brand moved onto the *type branching* page, and
  `Equal` — previously undocumented on the site — gained an *Equality* page
  carrying the one-level intersection caveat.
  
  The remaining 20 pages stay for now: `packages/type-plus/readme.md` links into
  them 122 times, so they cannot be removed without rewriting the published
  readme.
- 377d481: Correct the TSDoc for the `string`, `object`, `tuple` and `union` types, and pin every documented
  example to the implementation.
  
  Twenty-four documented claims did not match what the types actually resolve to:
  
  - `IsNotString<never>` and `IsNotString<unknown>` were documented as `false`; the special types are
    not strings, so the negation accepts them and both are `true`. `IsNotString<string | 1, {
    distributive: false }>` was documented as `false` and is `true`.
  - `IsStringLiteral` and `IsNotStringLiteral` illustrated the `exact` option with `'${number}'`, an
    ordinary string literal, where the template literal `` `${number}` `` was meant.
  - `IsObject`'s first example asserted `IsNotObject<object> // true` — the wrong type, and the wrong
    answer for it. The `{ selection: 'filter' }` examples for `IsObject`, `IsNotObject` and
    `IsNotTuple` were missing the option they were demonstrating.
  - `DropLast<[1, 2, 3]>` was documented as `[2, 3]`, copied from `DropFirst`; it is `[1, 2]`.
  - `IsNotTuple<[] | 1, { distributive: false }>` was documented as `false` and is `true`.
  - `TuplePlus.Find<[true, number | string], string>` was documented as `string | undefined`;
    `$unionNotMatch` defaults to `never`, so it is `string`. The example now shows both.
  - `TuplePlus.Filter`'s examples were written as bare `Filter`, which resolves to the unrelated
    array `Filter`, and `UnionType`'s examples were written as `IsUnion`.
  - The branch examples used names that do not exist — `$IsString.$Branch`, `$IsNotStringLiteral.$Branch`
    and the retired `$SelectionBranch` — and two of them named `IsString` in `IsTemplateLiteral`'s docs.
  
  On the docs site, `$ExtractManipulatedString<Uppercase<'abc'>>` was documented as `'abc'`. The
  intrinsic resolves before the type sees it, so the result is `'ABC'`; only an unresolved intrinsic
  can be seen through.
  
  `src/string/string_docs.spec.ts`, `src/object/object_docs.spec.ts`, `src/tuple/tuple_docs.spec.ts`
  and `src/union/union_docs.spec.ts` now pin every documented example with `testType.equal`, so an
  example that drifts from the implementation fails to compile.
- fd70b47: `IsNotAny`, `IsNotNever`, `IsNotUnknown`, `IsNotVoid`, `IsNotObject`, `IsNotString` and
  `NotAssignable` skip the options machinery when called without options, like their positive
  counterparts. Results are unchanged.
  
  Instantiations per use without options (TypeScript 6.0 and 7, 300 distinct inputs):
  
  | Type | Before | After |
  | --- | ---: | ---: |
  | `IsNotAny` | 29 | 10 |
  | `IsNotNever` | 29 | 13 |
  | `IsNotUnknown` | 29 | 12 |
  | `IsNotVoid` | 68 | 23 |
  | `IsNotObject` | 61 | 25 |
  | `IsNotString` | 59 | 24 |
  | `NotAssignable` | 67 | 39 |
  
  "Before" already includes the cheaper `$Special` guards from the same release. On 8.0.0-beta.11 each
  type cost 1.5 to 2 times its "Before" figure.
- 29f0d2f: Document the 8 undocumented exports in `src/predicates/` and the 7 branch
  markers in `src/$type/`.
  
  Every `@example` is pinned by a compiled assertion in
  `src/predicates/predicates_docs.spec.ts` and `src/$type/$type_docs.spec.ts`.
  
  `$Then`, `$Else`, `$Selection`, `$Distributive` and `$Exact` are what the
  `$Options`/`$Branch` convention rests on, so they now say what a caller passes
  and what comes back.
  
  Six of the predicates are listed in #665 for removal or migration. Each says so
  in its own TSDoc rather than reading as current API.
- d76aa71: Honor the special-type branch options in `IsPositive`, `IsNegative`, `IsInteger`, `IsNotPositive`, `IsNotNegative` and `IsNotInteger`.
  
  They declared `$any`, `$unknown`, `$never` and `$void` but ignored them. Passing one now overrides that branch:
  
  ```ts
  type R = IsPositive<any, { $any: 1 }> // was false, now 1
  type R = IsNotInteger<never, { $never: 3 }> // was true, now 3
  ```
  
  Without these options the results are unchanged.
- 2aa4e5e: `Add`, `Subtract` and `Multiply` now pass a failed input through the internal
  `NumericStruct` operations instead of unwrapping each input first (#303). The
  results are unchanged, including every `Fail` result and the results for union
  inputs.
- ec50ea6: Document the 9 undocumented exports in `src/math/`.
  
  Every `@example` is pinned by a compiled assertion in
  `src/math/math_docs.spec.ts`, so an example that drifts from the
  implementation fails to build.
  
  The edges these types were missing documentation for are the ones a caller
  cannot guess:
  
  - `GreaterThan` and `Max` accept `bigint` in their constraint but resolve to
    `Fail` for every `bigint` argument.
  - Arithmetic on fractional literals whose result is a whole number resolves to
    an error string rather than a number.
  - `Add`, `Subtract` and `Multiply` are exact decimal, so `Add<0.1, 0.2>` is
    `0.3` where the runtime gives `0.30000000000000004`.
  - Nothing guards overflow past `Number.MAX_SAFE_INTEGER`.
- f7e8f5c: Classify an intersection of a primitive with a record by its primitive constituent, fixing #429.
  
  `IsStringLiteral`, `IsTemplateLiteral`, and their negations read the kind of a string type through
  `` `${T}` ``, and `IsNegative`, `IsPositive`, `IsNotNegative` and `IsNotPositive` read a sign off the
  same template. TypeScript 5.1 stopped reducing an intersection inside a template
  ([microsoft/TypeScript#57918](https://github.com/microsoft/TypeScript/issues/57918), still open), so
  `` `${'abc' & { a: 1 }}` `` stayed unresolved and every one of those types answered as though the
  string or number were not there:
  
  ```ts
  type R = IsStringLiteral<'abc' & { a: 1 }, { exact: true }> // was false, now true
  type R = IsTemplateLiteral<'abc' & { a: 1 }> // was true, now false
  type R = IsNegative<-1 & { a: 1 }> // was false, now true
  ```
  
  The intersected members are now peeled off before the template is built, using TypeScript's
  inference to an intersection target (`T extends infer U & O`) rather than the template reduction TS
  withdrew. Both spellings of the members are handled — one record holding several
  (`'abc' & { a: 1, b: 2 }`) and several records (`'abc' & { a: 1 } & { b: 2 }`).
  
  Two shapes remain unreduced, both for the same upstream reason: an intersected index signature
  (`'abc' & Record<number, unknown>`), whose key is one `String` already declares, and an intersection
  nested inside a string manipulation type (`Uppercase<'' & { a: 1 }>`), which never surfaces as a
  constituent of the outer type.
- c8a49d8: Document the last 30 exports with no TSDoc, and give every family a page on the
  site.
  
  Closes #669. `pnpm docs:llms --undocumented` now reports `0 of 273`.
  
  The 30 fall into two kinds. Eight are the `*Plus` namespace re-exports —
  `ArrayPlus`, `NumberPlus`, `NumericPlus`, `TuplePlus`, `StringPlus` and the
  `B` / `Bit` pair — which are containers, so each gets one comment saying what
  it groups, how it differs from the same names on the top-level surface, and
  that its members carry their own docs. The other 22 are ordinary API and get
  prose plus a compiled example: the JSON types, `nominalMatch`, `isPromise`,
  `mapSeries`, `DropNull` / `DropNullable` / `DropUndefined`, `ToTuple`,
  `as` / `asAny`, `TypePlusOptions`, `AnyConstructor`, `AnyFunction`, `ChainFn`,
  `ContextBaseShape`, `ContextBuilder`, `SystemErrors` and `SystemErrorCodes`.
  
  The five families with no page on the site are resolved. `src/binary/` folds
  into Boolean and Logical, next to the boolean operators it mirrors, and
  `src/class/` folds into Function and Functional, since a class is a constructor
  function. `src/nodejs/`, `src/utils/` and the root files get pages of their own:
  Node.js, Utilities, and Type Sets and JSON. `llms.txt` no longer carries an
  "Undocumented families" bullet.
  
  Checking those examples against the compiler turned up thirteen documented
  claims the implementation disagrees with, corrected here rather than shipped:
  
  - `FindFirst<[true, number | string], string>` is `string`, not
    `string | undefined`; `FindFirst<Array<1 | 2 | 'x'>, number>` is `1 | 2`, not
    `1 | 2 | undefined`; `FindFirst<Array<string | number>, number>` is `number`,
    not `number | undefined`. Same three for `ArrayPlus.Find`.
  - The root cause of those six: `FindFirst` documented its options as
    `$noMatch` and `$unionMiss` defaulting to `undefined`. The real names are
    `$notMatch` and `$unionNotMatch`, and both default to `never`.
  - `KeepMatch<[1, 2, 3], number>` is `[1, 2, 3]`. Nothing is dropped, all three
    are numbers.
  - `FindLast`'s two examples were written as `ArrayPlus.Find<...>`, a different
    type that rejects tuples. The claimed results were right; the symbol was not.
  - `IsNotFunction<Function | 1, { distributive: false }>` is `true`, not
    `false`, and its `$Branch` example had `$Then` and `$Else` the wrong way
    round — `Function` is a function, so `IsNotFunction` takes the else branch.
  - `ExtractFunction`'s example was not valid TypeScript. It is
    `ExtractFunction<(() => void) & { a: 1 }>`.
  - `EitherOrBoth`'s own example called it by its deprecated name, `EitherAnd`.
  
  `IsFunction` and `IsNotFunction` also still referred to `$SelectionBranch`,
  retired in v8, in place of their own `$Branch`. Twenty-four other files still
  do; they belong to families outside this change.
  
  Two generator fixes back the count. `export * as X from './x.js'` aliases a
  *module* symbol, whose file-level doc comment TypeScript does not surface
  through `getDocumentationComment`, so eight namespaces were reported
  undocumented no matter what was written on them; the generator now reads that
  comment. And the coverage sentence used to say "the rest have a name and a
  signature only" when the rest were the `unpartial` re-exports, documented in
  that package.
- 1617cd3: Cut the type instantiations spent on special types. Results are unchanged.
  
  `$Special` detects `any`, `unknown`, `never` and `void` with cheaper checks, which saves about 28
  instantiations per use in every type built on it. `$MergeOptions` returns the defaults directly when
  there are no options to merge.
  
  `IsAny`, `IsNever`, `IsUnknown`, `IsVoid`, `IsObject`, `IsString` and `Assignable` also skip the
  options machinery when called without options. The four special-type predicates check `T`
  directly. The other three answer through the new `$Special.Values`, which picks an answer by special
  type the same way `$Special` does.
  
  Instantiations per use without options (TypeScript 6.0 and 7, 300 distinct inputs):
  
  | Type | Before | After |
  | --- | ---: | ---: |
  | `IsAny` | 52 | 10 |
  | `IsNever` | 53 | 13 |
  | `IsUnknown` | 52 | 12 |
  | `IsVoid` | 102 | 23 |
  | `IsObject` | 101 | 25 |
  | `IsString` | 97 | 24 |
  | `Assignable` | 123 | 39 |
- 3e4289a: The remaining predicates built on `$Special` skip the options machinery when called without options,
  like `IsString` and `IsObject`. They answer through `$Special.Values`. Results are unchanged.
  
  This covers the `array`, `bigint`, `boolean`, `function`, `null`, `number`, `symbol`, `tuple` and
  `undefined` predicates, `ArrayPlus.IsReadonly`, `IsNumeric`, the numeric literal predicates, and the
  string literal and template literal predicates, each with its `IsNot*` counterpart.
  
  Instantiations per use without options (TypeScript 6.0, 300 distinct inputs; TypeScript 7 is within 2):
  
  | Type | Before | After |
  | --- | ---: | ---: |
  | `IsReadonly` | 40 | 26 |
  | `IsArray` | 63 | 23 |
  | `IsNotArray` | 63 | 23 |
  | `IsBigint` | 60 | 23 |
  | `IsNotBigint` | 59 | 23 |
  | `IsBigintLiteral` | 58 | 36 |
  | `IsNotBigintLiteral` | 60 | 38 |
  | `IsBoolean` | 60 | 23 |
  | `IsNotBoolean` | 59 | 23 |
  | `IsTrue` | 51 | 23 |
  | `IsNotTrue` | 53 | 23 |
  | `IsFalse` | 51 | 23 |
  | `IsNotFalse` | 53 | 23 |
  | `IsFunction` | 58 | 24 |
  | `IsNotFunction` | 59 | 24 |
  | `IsNull` | 51 | 23 |
  | `IsNotNull` | 53 | 23 |
  | `IsNumber` | 58 | 23 |
  | `IsNotNumber` | 58 | 23 |
  | `IsNumberLiteral` | 60 | 38 |
  | `IsNotNumberLiteral` | 60 | 38 |
  | `IsNumeric` | 52 | 23 |
  | `IsNotNumeric` | 52 | 23 |
  | `IsIntegerLiteral` | 84 | 62 |
  | `IsNotIntegerLiteral` | 85 | 63 |
  | `IsPositiveLiteral` | 84 | 62 |
  | `IsNotPositiveLiteral` | 85 | 63 |
  | `IsNegativeLiteral` | 84 | 62 |
  | `IsNotNegativeLiteral` | 85 | 63 |
  | `IsStringLiteral` | 67 | 39 |
  | `IsNotStringLiteral` | 68 | 40 |
  | `IsTemplateLiteral` | 74 | 45 |
  | `IsNotTemplateLiteral` | 76 | 45 |
  | `IsSymbol` | 51 | 23 |
  | `IsNotSymbol` | 53 | 23 |
  | `IsTuple` | 51 | 24 |
  | `IsNotTuple` | 52 | 24 |
  | `IsUndefined` | 51 | 23 |
  | `IsNotUndefined` | 53 | 23 |
- f308d82: Accept readonly arrays and tuples in `Reverse`, `DropFirst`, `DropLast`, `CommonPropKeys`, `TuplePlus.CommonPropKeys` and `MapToProp`.
  
  These constrained their input to mutable arrays, so an `as const` tuple failed the constraint.
  `Reverse`, `DropFirst` and `DropLast` keep `readonly` on the result, as `ArrayPlus.Reverse` does:
  `Reverse<readonly [1, 2]>` is `readonly [2, 1]`, and `DropFirst<readonly ['x']>` is `readonly []`.
  Mutable input gives the same result as before.
- 9ed5026: Correct the `src/**/readme.md` pages, which documented a v7 API that no longer exists.
  
  #667 deleted 13 of the 33 legacy readme pages because nothing linked to them. The surviving 20 are
  linked from `packages/type-plus/readme.md` — the npm landing page — and nothing stopped them
  drifting the same way. They had: **40 of their 117 source links pointed at files deleted in the v8
  rewrite**, and the prose around them documented types that are no longer exported.
  
  Replaced with the types that exist, each verified against the compiler:
  
  - `StringType` / `StrictStringType` / `IsStrictString` and their negations →
    `IsString<T, { selection: 'filter' }>` and `{ exact: true }`.
  - `FunctionType` / `StrictFunctionType` and their negations → `IsFunction` and `{ exact: true }`.
  - `ObjectType`, `SymbolType`, `TupleType`, `ArrayType`, `AnyOrNeverType` and their negations →
    `IsObject`, `IsSymbol`, `IsTuple`, `IsAnyOrNever`.
  - `IsStrictNumber` and `IsStrictBoolean` → the `{ exact: true }` option on `IsNumber` and
    `IsBoolean`.
  - The retired `$SelectionBranch` → each type's own `$Branch`, or `$Selection.Branch` for the `Has*`
    family, which has no namespace of its own.
  - `$NeverOptions` / `$NeverBranch` / `$NeverDefault` → the `$Never.*` members that replaced them.
  
  Two claims were wrong on their own terms rather than merely outdated:
  `IsStrictFunction<Function & { a: 1 }>` was documented as `never`; the intersection collapses to
  `Function`, so it is `true`. And `src/null/readme.md` documented a type called `IsNotnull`.
  
  Also fixes three broken links: `./array.find_last.tsl19` (missing `#`), `./array.concat.ts`
  (the file is `array_plus.concat.ts`), and `./src/mix-types/readme.md` on the npm landing page
  (the directory is `mix_types`).
  
  `src/readme_docs.spec.ts` now pins every example on these pages with `testType.equal`, so the same
  drift fails to compile next time.
- eae3b19: Rename the `Seperator` type parameter of `StringSplit` and `StringPlus.Split` to `Separator`. Type parameter names are not part of the call signature, so existing code keeps working.
- 8957681: Correct the TSDoc for the numeric types.
  
  `IsNegative<any>`, `IsPositive<any>`, `IsNotNegative<any>` and `IsNotPositive<any>`
  were documented as `boolean`. The special types are not numeric, so the sign checks
  reject them: `IsNegative<any>` and `IsPositive<any>` are `false`, and their negations
  are `true`. `IsInteger<number>` and `IsNotInteger<number>` were documented as `false`
  and `true`; the wide `number` type contains both integers and non-integers, so both
  resolve to `boolean`.
  
  The numeric predicates now document their `filter` selection, union distribution and
  `$Branch` options in the same shape as the rest of the library, and the stale
  `$SelectionBranch` name in the `number` and `bigint` examples is replaced by the
  `$Branch` each type actually exports.
  
  The `number` examples for disabling union distribution used `number | 1`, which
  TypeScript collapses to `number` — so they demonstrated nothing and stated the wrong
  result. They now use `1 | string`, which is a real union.
  
  Every documented example across `numeric`, `number` and `bigint` is now asserted by
  that type's own spec, so an example that drifts from the implementation fails to
  compile.
- ffc6fae: Ship a generated `llms.txt`.
  
  `llms.txt` is the orientation layer for an agent meeting the library cold: what
  `type-plus` is, the `Is*` / `$Options` / `$Branch` conventions that govern nearly
  every type in it, and which families exist. Per-symbol detail stays in the
  `.d.ts`, which the agent already has.
  
  The file is generated from the exported surface of `src/index.ts` by
  `scripts/generate-llms-txt.mjs`, never hand-written, and `pnpm docs:llms:check`
  fails the build when it drifts. It is listed in `files`, so it reaches
  `node_modules/type-plus/llms.txt`, and it is also published to
  `https://cyberuni.github.io/type-plus/llms.txt`.
- a75d2ee: Report a non-object options argument (`IsObject<T, string>`) as `Type 'string' has no properties in common with type '$Options'`, instead of listing every member of `string` as an unknown option.
- 3a10ccb: Retire the `*_docs.spec.ts` convention. A test belongs with the behavior it
  checks, not with where the claim came from.
  
  #662 introduced one file per family collecting every assertion that mirrored a
  TSDoc `@example`, and #672 through #674 extended it. That split the suite along
  the wrong axis: `IsNumber`'s union behavior was asserted in both
  `is_number.spec.ts` and `number_docs.spec.ts`, and a reader of either had no
  way to know the other existed.
  
  All twenty of those files are dissolved into the per-symbol specs, each
  assertion placed under the test that already covers that behavior. Most were
  duplicates and are simply gone — 214 of them in `number` and `numeric` alone,
  where the per-symbol specs already made every claim. What survived is what the
  per-symbol specs were missing, and pulling it across exposed real gaps:
  `Increment` and `Decrement` had no test anywhere, `Widen` had no spec file at
  all, and `Abs` covered neither zero nor a floating-point input.
  
  `llms.txt` no longer claims that a named list of families has every example
  pinned. That sentence was derived from a glob for `*_docs.spec.ts`, which only
  ever proved the file existed, and there is no honest way to compute it now.
  `AGENTS.md` states the rule that replaces it.
- e4a3bc0: Stop emitting `esm/package.json`, and declare `"sideEffects": false` in the
  `cjs/package.json` marker.
  
  The package root already declares `"type": "module"`, so `esm/*.js` are ESM by
  inheritance — the marker restated what was already true. It was also costing
  consumers tree-shaking. Bundlers read `sideEffects` from the nearest
  `package.json` describing a module, and `esm/package.json` became that file for
  every ESM entry point while carrying no `sideEffects` field, so webpack fell
  back to assuming side effects. Bundling an ESM consumer that imports a single
  symbol produced 32,779 bytes across 21 modules with the file present and 707
  bytes across 2 modules without it. Rollup with `@rollup/plugin-node-resolve`
  produced byte-identical output either way — its own static analysis drops the
  unused modules regardless — so this was a webpack-class regression, not a
  universal one.
  
  The `cjs/package.json` marker stays: without it Node reads `cjs/index.js` as
  ESM and its `require()` calls resolve against the caller. It now also carries
  `"sideEffects": false`, since it shadows the root field for CJS consumers the
  same way.
- a483bc7: Fix TSDoc copy-paste bugs and tag drift.
  
  The `$` type util docs of `IsNotBigintLiteral`, `IsNotSymbol`, `NotAssignable`, `IsNotTuple`, `IsNotObject`, `IsVoid`, `IsNotVoid`, `IsNotUndefined`, `IsNotStringLiteral` and `IsNumeric` described the wrong type or dropped the negation; they now describe what each checks.
  `IsTemplateLiteral`, `IsNotTemplateLiteral`, `IsAny` and the `logical` predicates now use the same `🎭 *predicate*` and `🔢 *customize*` tags as every other predicate.
  
  `EitherOrBoth`, `PrimitiveTypes`, `ComposableTypes` and `NonComposableTypes` now carry a tag and a pinned `@example`.
- 383e276: Fill TSDoc and `@example` gaps on public exports.
  
  Newly documented: `ArrayPlus.PadStart`, `stub.build` and `stub.builder`.
  The `ArrayPlus.Reverse` doc comment was a plain `/*` comment and did not show up in the `.d.ts`; it now does.
  `stub.build` and `stub.builder` carry their TSDoc on a merged `stub` namespace, because the `.d.ts` emit dropped it from the expando assignments.
  
  Added `@example`s to `At`, `Tail`, `UnionKeys`, `UnionOfValues`, `SubUnion`, `Widen`, `Partial`, `PartialPick`, `PartialOmit`, `Pick`, `Omit`, `OptionalProps`, `ExtractFunction`, `ExcludePropType`, `KeyTypes`, `AdjustExactOptionalProps`, `RecursiveIntersect`, `And`, `Or`, `Not`, `Xor`, `Brand`, `Flavor`, `StringToNumber`, `StringToBigint`, `StringToNumeric`, `NumericToString`, and the `$Any`, `$Never`, `$Unknown` and `$Void` markers, whose examples were pseudo-code before.
  A `testType.equal` in each symbol's spec pins every example.
  
  Fixed two wrong examples: the `selection: 'filter'` example of `HasUndefined` left out the option, and one `PadStart` line said it showed an ignored `MaxLength` but showed padding.
- 214a71c: Link the readme to the new [v7 to v8 migration guide](https://cyberuni.github.io/type-plus/guides/migrating-to-v8/), which lists every breaking change with a before and after example.
  
  Correct the `ObjectPlus.Merge` signature in `src/object/readme.md`: it takes `A` and `B` only, since its unused options parameter was removed in 8.0.
- f3ae938: Document the v8 beta status in the readme.
  
  v8 is in active development again on the `beta` dist-tag, and breaking changes are
  expected between beta releases. The readme now says so, and tells consumers on the beta
  to pin an exact version and upgrade deliberately, or to stay on the latest official
  release until v8 is stable.
- 2a0189e: A whole-number result from fractional inputs is now a numeric literal.
  
  `Add<1.5, 2.5>` is `4`, `Subtract<1.5, 0.5>` is `1` and `Multiply<0.5, 4>` is `2`.
  Each used to resolve to an error string such as `"The value '4.0' cannot be represented as bigint or number"`.
  `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual`, `Max` and `Min` now compare a fractional pair whose difference is a whole number: `GreaterThan<1.5, 2.5>` is `false` instead of `never`.
- 46e6185: Document the 36 undocumented exports in `src/object/`.
  
  Every `@example` is pinned by a compiled assertion in
  `src/object/object_docs.spec.ts`, so an example that drifts from the
  implementation fails to build.
  
  Four of the newly documented types do not do what their names say. The
  documentation records the behavior rather than changing it:
  
  - `KnownKeys<T>` resolves to `never` for every `T` on every supported
    TypeScript version.
  - `KeysOfOptional<T>` returns `keyof T` when every property is required, and
    `never` as soon as one is optional.
  - `RecursiveRequired<T>` does not descend into optional properties.
  - `hasKey()` and `hasProperty()` test truthiness rather than key presence, and
    `getField()` replaces any falsy value with the default.

## 8.0.0-beta.11

### Minor Changes

- 23ecd4a: Support TypeScript 5.4 and up.
  
  The `typescript` peer range widens from `>= 5.6.0` to `>= 5.4.0`. Nothing in
  the published types ever required 5.6 — the range was simply narrower than
  what the compiler matrix tested. `verify:dts` now type-checks the emitted
  `esm/index.d.ts` with 5.4, 5.5, 5.6 and 6.0, so the range is checked rather
  than asserted.
  
  The package is also now built with TypeScript 7 — one build, as before.
  Emitted JavaScript is unchanged; the declarations differ only in how the
  compiler renders them.

## 8.0.0-beta.10

### Patch Changes

- e58fac6: Ship a `cjs/package.json` marker so `require('type-plus')` works again.
  
  The package root declares `"type": "module"`, so Node treated the CommonJS
  output in `cjs/` as ESM. `cjs/index.js` then resolved its own `require()`
  calls against the caller instead of against the package, and every CJS
  consumer failed with `Cannot find module './array/array_plus.js'`.
  
  The build now writes `cjs/package.json` (`{"type":"commonjs"}`) and, for
  symmetry, `esm/package.json` (`{"type":"module"}`) after each compile. The
  7.x build emitted the CJS marker via `buddy ts build cjs`; moving to a plain
  `tsc` emit dropped it.

## 8.0.0-beta.9

### Patch Changes

- bd98d9b: Update runtime dependencies: `tersify` `^3.11.1` -> `^4.0.6` and `unpartial` `^1.0.4` -> `^1.0.7`.
  
  Both are runtime `dependencies` of `type-plus`, so this changes what consumers resolve.
  
  Two consumer-visible consequences, neither of which touches the type-level API:
  
  - `assertType`'s failure message renders the validator through `tersify`, and `tersify@4`
    preserves the quote style of the original source instead of normalising it to double
    quotes. A validator written as `subject => typeof subject === 'boolean'` now reports
    `subject fails to satisfy subject => typeof subject === 'boolean'` rather than
    `... === "boolean"`. Only the diagnostic string changed; the assertion behaviour did not.
  - `unpartial@1.0.7` declares `engines: { node: '>= 20' }`, so the effective Node floor for
    `type-plus`'s runtime dependencies is Node 20. `tersify@4` also targets ES2020 (it was
    ES5 in v3).

## 8.0.0-beta.8

### Patch Changes

- 929fb13: Add `typescript` peer dependency (v5.6.0 or higher).
- 3c8a66a: Update `AdjustExactOptionalProps` to trim empty object (`{}`) when the input type has only optional or required properties.
- 3dc8849: Preserve `any` and `unknown` in `Properties<T>` so they are returned unchanged instead of mapping to object types. Expand JSDoc with description and examples.

## 8.0.0-beta.7

### Minor Changes

- 335b870: Rename `$ExactOptions` to `$Exact.Options`,
  `$ExactDefault` to `$Exact.Default`,
  `$IsExact` to `$Exact.Parse`
- 4b2b89c: Replace `Equal` with the new `$Equal` type.
- d418300: Rename `$IsDistributive` to `$Distributive.Parse`.
- 1debfc2: `$Equality` to `$Equal`.
- 407b3d3: Deprecate `NoInfer`.
- 3d70869: Remove `$Override`. It is not needed.
- abdc5fe: Update bit types
- 53f6c0b: Consolidate `$Selection` types.
- 1c7bab7: Deprecate `Failed` and `FailedT`.
- 2ed6063: Update `$Type` to work with primitive types and improve object type usage.
- 19663d7: Rename `$SpecialType` to `$Special`.
- f09ef4d: Add `$Void` support.
- d5e732a: Update `Equal` signature and implementation.
  Deprecate `IsEqual` and `IsNotEqual` in favor of `Equal`.
- 5263e8f: Rename `$DistributiveOptions` to `$Distributive.Options` and `$DistributiveDefault` to `$Distributive.Default`.
- 51a7bea: Rename `$Select` to `$Equal`.
  Remove `$SelectStrict`, use `$Equal<T, U, { exact: true }>` instead.
- b150471: Updato logical types.
- ed723c7: Add `$Void` support to `IsAny` and `IsNotAny`.
- c56d4a0: Change `$ResolveBranch` type parameters order.
  `T` is moved to the last position as `D` (as it is the default value), and made optional.
- b364e73: Export `$Exact`.

### Patch Changes

- e110219: Fix `$ResolveOptions` type to handle `undefined` value.
- 20ded29: Use `fn.apply` instead of spread.
  It has better performance and function that are already bound continue to work as expected.

  ```ts
  const bindFn = fn.bind(This);

  bindFn.apply(null, args); // `this` is not affected
  ```

## 8.0.0-beta.6

### Minor Changes

- cb37ca4: Add `AdjustExactOptionalProps`.

## 8.0.0-beta.5

### Minor Changes

- 17bf492: Remove `$Exact` namespace.
  `$Exact.$Options` is now `$ExactOptions`.
  `$Exact.$Default` is now `$ExactDefault`.
  `$Exact.$IsExact` is now `$IsExact`.

### Patch Changes

- ac73d79: Removing incorrect usage of the `typesVersions` field in `package.json`.
- 1e5108d: Add `SubUnion` type.
- 37e47dc: Remove `$Exact` branch type. It is not needed anymore.

## 8.0.0-beta.4

### Minor Changes

- 2d4d9b4: Reintroduce CJS support.

## 8.0.0-beta.3

### Patch Changes

- bbe256cb5: Remove `exports.default` in `package.json`.

  That provide the wrong file to systems expecting CJS.
  May need to add a different one for browser-spec.

## 8.0.0-beta.2

### Minor Changes

- f9821214a: Update to require typescript 5.4.

### Patch Changes

- 4ae069b28: Fix `IsPositive<number & { a: 1 }>` should return `boolean`
- 72272509c: Simplify `Omit` type as the simpler code is working with typescript 5.4
- 8901e750a: Work around excessive stack depth error in TS 5.4 for type `Zeros`.
- b480c6c2b: Update some docs under `numerics`
- 3d56d1a39: Fix `IsInteger<number & { a: 1 }>` should returns `boolean`
- cc94afdc3: Fix `IsNegative<number & { a: 1 }>` should return `boolean`

## 8.0.0-beta.1

### Major Changes

- a27e32e4e: Update `IsSymbol` and variances
- 3957e3193: Update `IsUnknown` and `IsNotUnknown`. Reomove `UnknownType` and `NotUnknownType`.
- d677a793e: Remove `StrictBigintType` and `NotStrictBigintType`
- 9e51d0b09: Remove `NonUndefined`. Use `Exclude` instead.
  Remove `NonNull`. Use `Exclude` instead.
- 25b5d31f1: Remove `Positive`, `Negative`, `NumericType`, `NotNumericType`,
- 7e2ab3925: Update `IsTuple` and variances.
- 322a33df0: Update `IsString` and its variances.

### Minor Changes

- 33c02089f: Update `IsFunction`, `IsNotFunction`, `IsStrictFunction`, `IsNotStrictFunction`.

  Remove `FunctionType`, `NotFunctionType`, `StrictFunctionType`, `NotStrictFunctionType`.

- 4c991f199: Add `Assignable<A, B>`.
  Deprecated `CanAssign<A, B>` and `StrictCanAssign<A, B>`.
- d8848947a: Add `$DefineInputOptions` and `$DefineBranchOptions`.
  Add support of handing `$any`, `$unknown`, `$never` for `IsAny`.

  Add `$ResolveBranch` that fixes the `unknown` passthrough issue.

  The types will be able to use in the form of `IsAny<T, { $then:..., $else:...}>`, hopefully.

  It's still not recommended to do so, but at least it will not produce weird results.

  Will need to convert other types to support that and add tests for them.

- 4dc227a62: Update `IsObject` and variants

### Patch Changes

- 973cc4a9f: Move source under `packages/type-plus`.

## 8.0.0-beta.0

### Major Changes

- 2a0d791c6: Rename `case*` to `$*` to make them easier to use.
- 061640050: Update and release as ESM package only.

### Minor Changes

- afac18a02: Add `IsStrictObject<T>` type.
- b98ed6d9f: Accept `readonly` for array.
  Add `ArrayPlus.IsReadonly`.

  Fix `ArrayPlus.Reverse` to support `readonly`.

- 69c540985: Add `Merge<A, B>` and `ObjectPlus.Merge<A, B>`
- de549578a: Add customize support for `ArrayPlus.Filter`
- 711639289: Add `Box<T>` to box primitive types to their boxed types.

### Patch Changes

- 3ed4dce5e: Optimize `SplitAt` by moving never check of `DeleteCount` to the top.
- 5535a4a6d: fix `IsArray<never[]>`
- d852d76b3: Add docs for `ArrayPlus.IsReadonly`.

  The following are internal changes thus not considered a breaking change:

  - Replace `MergeOptions`/`MergeCases` with `TypePlusOptions.Merge`.
  - Rename `TypePlusOptions.Predicate` to `TypePlusOptions.Selection`.

## 7.6.0

### Minor Changes

- 036094ba5: Support `Delete` and `Insert` for `SplitAt`.

### Patch Changes

- e76c6895d: Add keywords

## 7.5.0

### Minor Changes

- 4f1e6e813: Add `UnionType` and `IsUnion`
- 1bee3922b: Improve `FindFirst` and `ArrayPlus.Find` to support `union_miss` and `never` cases,
  and some bug fixes.
- b3d0af0d2: Export the improved `Required` type.
- bc535d4dd: Support customization for `Head` and `Tail`
- d2f97ca18: Add options support for:

  - `TupleType`, `IsTuple`, `NotTupleType`, `IsNotTuple`
  - `DropFirst`, `DropLast`,
  - `FindFirst`, `ArrayPlus.FindFirst`, `TuplePlus.FindFirst`

  Add `MergeOptions`.
  Add `NotUnknownOr` (all use cases are handled by `MergeOptions` at the moment)

- 94bb1c00c: Improve `FindFirst`,
  add `ArrayPlus.Find` and `TuplePlus.Find`
- 4e7e31098: Clean up `CommonPropKeys`.

  Add `ArrayPlus.CommonPropKeys` and `TuplePlus.CommonPropKeys`.
  Add support of `caseNever`.

- 7a647ca41: Support override `never` case for `TupleType`, `IsTuple`, `IsNotTuple`, and `NotTupleType`

### Patch Changes

- 91211c9b5: Rename `caseNoMatch` to `caseNotMatch`.
  Rename `caseUnionMiss` to `caseUnionNotMatch`.

  Change `caseUnionNotMatch` default from `undefined` to `never`,
  making it defaults to the type behavior instead of JavaScript behavior.

- 8a60488be: Move TestType under `testType` so that it is exported

## 7.4.0

### Minor Changes

- b55a61de3: Deprecate `drop()` as it does not sufficiently support the needed types.
- cb2c68694: Add `extends()`, `union()`, `intersect()`, `union_*`, `intersect_*` to `InspectedType`.

### Patch Changes

- 81158731b: Separate `Filter` and `PadStart` for array and tuple
- 9f08f5635: Improve `Head` and `Last` to support empty_tuple override
- 9f08f5635: Improve `IntersectOfProps` to work with array just for completeness.
- 810181628: Improve `DropFirst` and `DropLast` to support overriding cases.
- 58da4b3ee: Update export field to export `./package.json`.
- 2454ab228: Improve `CommonPropKeys`

## 7.3.1

### Patch Changes

- 90eb2a492: Update package.json try fixing readme references

## 7.3.0

### Minor Changes

- e8547eb88: Add `IsOptionalKey<T, K>`.
- bd6c695a2: Add `OptionalProps<T>`.
  Improve `OptionalKeys<T>` and `IsOptionalKey<T, K>`
- d3faa0bff: Add `OptionalKeys<T>`

### Patch Changes

- d214ce6d7: Improve `testType.inspect<T>(fn)` to provide more information about `T`.

  Not consider as breaking change as the function is not expected to be use in any code.

## 7.2.1

### Patch Changes

- 6be5fa7b0: Improve `IsLiteral` type to support `boolean`, `bigint`, and `symbol`.
- 0f0b9f8e0: Improve `LeftJoin` type behavior.

## 7.2.0

### Minor Changes

- a52cce02: Add `testType.inspect<T>(fn)` for easy type inspection.

## 7.1.1

### Patch Changes

- 26537d8e: Improve `RecursivePartial` to work with function type.
  Also add `| undefined` to make it compliant with `exactOptionalPropertyTypes`.

## 7.1.0

### Minor Changes

- aacb1ff4: Add `AnyOrNeverType` for parity.

  Update some code's JSDocs.

### Patch Changes

- ede34c22: Improve `exports` field
- 74a71e35: remove extra empty `{}` for `LeftJoin`
- 2d74ff0b: Support `verbatimModuleSyntax`

## 7.0.1

### Patch Changes

- 946c6023: Remove `@internal`. It is causing those types to be skipped from output (cjs/esm/\*.d.ts).

## 7.0.0

### Major Changes

- 91c954fb: Remove `Digit` and `DigitArray`.

  They are internal types to begin with.
  They were exported probably to fix the "type cannot be named" error.

- 469c8bd2: Fix array `PadStart`/`PadLeft` that triggers an infinite loop.

  Change default `PadWith` from `any` to `unknown` (breaking).

### Minor Changes

- e11d43c5: Expose `FindLast` also as `ArrayPlus.FindList`.

  Improved its handling of array.

- 25e5fcb2: add `NumericPlus`
- ee14247c: Add `ArrayPlus.SplitAt`
- a49abe20: Mark the following code as deprecated:

  - `isType.t()`
  - `isType.f()`
  - `isType.never()`

- 4352d514: Add `StringToNumber`, `StringToBigint`, and `StringToNumeric`
- e93e366d: Add alternative `Partial<T>` type that works with `exactOptionalPropertyTypes`.
- 10af3634: Add `ArrayPlus.Reverse<A>`
- 82ffd7d9: Add `NumericToString`
- 72aca9d0: Add `MathPlus.ToNegative`
- 09495bec: Add `ArrayPlus.Entries<A>`.
- 3e0e199b: Add remaining types to `testType.*`.

  `testType` is changed to a proxy to simplify implementation.

- 73bbcf0e: Add `PadStart`, deprecase `PadLeft`
- 65e84c4b: Expose `FindFirst` also as `ArrayPlus.Find`.

  Improved its handling of array.

- d2997ded: Deprecate `Equal` and `NotEqual`. They are renamed to `IsEqual` and `IsNotEqual`.

  `Equal` and `NotEqual` will be changed to `filter` variant (a.k.a. `parse` variant) in the future.

- 180a455e: Add `TuplePlus.PadStart`.
- 7bf5d39e: Add `StrictCanAssign<A,B>` and `testType.strictCanAssign()`
- 010a7880: Deprecate `assertType(subject constructor)`.
  Add `T/F` to `Extendable` and `NotExtendable`.
- 74cc6545: Alias `Some` under `ArrayPlus.Some`.
- 4054c64b: `GreaterThan` and `Max` now support floating point and negative numbers, and `bigint`

### Patch Changes

- 84617522: `At` should return `V | undefined` for tuple when `N` is `number` (or `any` which includes `number`).
- aaffd23e: fix `Some<Array<number | string>, number>` to return `boolean`.
  This is because besides `Array<number | string>` can be `[1, 'a']`,
  it can also be:

  ```ts
  const v: number | string = 123;

  const a: Array<number | string> = [v];
  ```

  So `Some<Array<number | string>, number>` should distribute and return `boolean`.

- 4878eb07: `At` should return `V | undefined` for array.
- afc1840c: Add `Upper` and `Lower` for `IndexAt`.

  This allow fine-grained control over the `IndexAt` behavior,
  when the value is out of bounds.

  This is used in cases where out-of-bounds values are coarsen to the upper and lower bound of the subject array.

- d31ea31f: Improve `Abs` to work with `bigint`

## 6.8.1

### Patch Changes

- caa70e9e: Support isolated stub.builder use case.

## 6.8.0

### Minor Changes

- 38b59e9b: Add `stub.builder()`
- c2b6f375: Add more `testType.*`:

  `testType.undefined()`
  `testType.null()`
  `testType.bigint()`
  `testType.strictBigint()`
  `testType.string()`
  `testType.strictString()`

### Patch Changes

- 38b59e9b: `stub.build()` should not accept no `init` value.

## 6.7.1

### Patch Changes

- 963f8a4a: Pass stub value to init function for `stub()`

## 6.7.0

### Minor Changes

- cf32375f: Add `NoInfer<T>` and improve `stub()`

## 6.6.0

### Minor Changes

- e098b7c3: Add `StringSplit`
- 6a4bfd71: Add `StringIncludes` type.

### Patch Changes

- a9825e69: Update JSDocs
- 7496bbaf: Remove extra unique symbol.
- f52c794b: Fix `Equal<A, B>` to handle optional param.

## 6.5.0

### Minor Changes

- 99afa70a: Add `Failed` and `FailedT` error type.

### Patch Changes

- c741e86e: Improve `Brand` and `Flavor` to handle all types.
  Added `Branded` and `Flavored` interface to improve their rendering in IDE.

## 6.4.0

### Minor Changes

- bcc4b094: Adding a new set of types for type-level programming.

  - `IsAnyOrNever`
  - `AnyType`, `IsAny`, `NotAnyType`, `IsNotAny`
  - `NeverType`, `IsNever`, `NotNeverType`, `IsNotNever`
  - `StrictBooleanType`, `IsStrictBoolean`, `NotStrictBooleanType`, `IsNotStrictBoolean`
  - `BooleanType`, `NotBooleanType`, `IsNotBoolean`
  - `TrueType`, `IsTrue`, `NotTrueType`, `IsNotTrue`
  - `FalseType`, `IsFalse`, `NotFalseType`, `IsNotFalse`
  - `ObjectType`, `IsObject`, `NotObjectType`, `IsNotObject`
  - `StrictFunctionType`, `IsStrictFunction`, `NotStrictFunctionType`, `IsNotStrictFunction`
  - `FunctionType`, `IsFunction`, `NotFunctionType`, `IsNotFunction`
  - `UndefinedType`, `IsUndefined`, `NotUndefinedType`, `IsNotUndefined`
  - `NumberType`, `IsNumber`, `NotNumberType`, `IsNotNumber`
  - `StrictNumberType`, `IsStrictNumber`, `NotStrictNumberType`, `IsNotStrictNumber`
  - `StringType`, `IsString`, `NotStringType`, `IsNotString`
  - `StrictStringType`, `IsStrictString`, `NotStrictStringType`, `IsNotStrictString`
  - `SymbolType`, `IsSymbol`, `NotSymbolType`, `IsNotSymbol`
  - `BigIntType`, `IsBigInt`, `NotBigIntType`, `IsNotBigInt`
  - `StrictBigIntType`, `IsStrictBigInt`, `NotStrictBigIntType`, `IsNotStrictBigInt`
  - `VoidType`, `IsVoid`, `NotVoidType`, `IsNotVoid`
  - `UnknownType`, `IsUnknown`, `NotUnknownType`, `IsNotUnknown`
  - `Positive`, `IsPositive`, `NotPositive`, `IsNotPositive`

  Adding a new `testType` for testing.
  It provides better testing support compares to `isType` and `assertType`.

  Improve:

  - `Equal`: to support all known scenarios.

## 6.3.0

### Minor Changes

- 1168acaa: Add `TupleType`

### Patch Changes

- 97888e9e: `Equal` handles tuple

## 6.2.0

### Minor Changes

- bc82e907: Fix number types to support `never` correctly.

  Add `IsInteger`, `Positive`.

### Patch Changes

- 23fd42a3: Fix `NumberType` to handle `any` and union.

## 6.1.0

### Minor Changes

- b6403520: Add `ArrayType<A>`
- 569ff770: Export `Concat` under `ArrayPlus`.
- 15257ec3: Add `ArrayPlus.IsIndexOutOfBound<A, N>`
- 82bed0e2: Add `ArrayPlus.IndexAt`.

  Update `At` to use `IndexAt` to get consistent results.

- 015d046e: Fix `IsAny` and add to `AnyType`.
  Now using the same mechanism from `ts-essentials`.
- 3ff303ce: Add `NumberType<T>`

### Patch Changes

- 812949be: Default `CreateTuple<_, T>` to `unknown`.

  With TypeScript 5.0, the tuple size limit is now 9999.

- 52d62003: Clean up type imports.
  Use `Awaited` instead of `PromiseValue`.

## 6.0.0

### Major Changes

- 3a01eb6a: CJS target upgraded to ES2020

### Minor Changes

- 35b489de: Add the following:

  - `isType.never`
  - `Numeric`
  - `Zero`
  - `Integer`
  - `Negative`
  - `NonNegative`
  - `NumberPlus.Numeric`
  - `NumberPlus.Zero`
  - `NumberPlus.Integer`
  - `NumberPlus.Negative`
  - `NumberPlus.NonNegative`
  - `At`
  - `ArrayPlus.At`
  - `ArrayPlus.Concat`

### Patch Changes

- 33b78a76: Add `module` field for `webpack` 4 compatibility.

## 5.6.0

### Minor Changes

- 15443f6d: `stub.build()` now supports an initializer function.
  This allows the init value to be randomized.

## 5.5.2

### Patch Changes

- ce86656f: defaults inspector of `inspect()` to `console.dir()`

## 5.5.1

### Patch Changes

- b02fbae2: Each `extender` will now only execute once,
  across the extend tree.

## 5.5.0

### Minor Changes

- 0247123b: Add `AwaitedProps<T, P>`

  This is useful when working with `context()` where the props are Promise

### Patch Changes

- 6b109359: Allow `context().extend()` to specify type

## 5.4.1

### Patch Changes

- 48520281: Fix `context()` to support `extender` which only needs a partial of the current context.

## 5.4.0

### Minor Changes

- 9add14dc: Add `context()` builder

## 5.3.0

### Minor Changes

- d7338cb2: Add `Then, Else` support to logical types

### Patch Changes

- 29cf3b12: Update JSDocs for ExtractFunction
- 29cf3b12: Improve `Equal<A,B>`
- 5e21ddfe: Update JSDoc for `compose()`

## 5.2.0

### Minor Changes

- 340d54e: Add subject passthrough to object key utilities

### Patch Changes

- f0761b0: Mark inspector param as `Readonly<T>`

## 5.1.0

### Minor Changes

- 1a51b1f: add `inspect()`
- b203aab: deprecates `PromiseValue`. Use the built-in `Awaited<T>` instead.

## 5.0.0

### Major Changes

- d43213f: Deprecates `isConstructor`.
  It cannot reliably detect non-constructors as normal functions and transpiled arrow functions are both returned true.

  Add `isInstanceof()` to do `instanceof` check against `unknown` or union types of constructor and other types.

  `isType()` does not accept `AnyConstructor` anymore. Use `isInstanceof()` instead (breaking).

### Bug Fixes

- release ci ([ed58811](https://github.com/unional/type-plus/commit/ed588111e6cde3cd65f2bcbe3dc474b03c498483))

## [4.18.1](https://github.com/unional/type-plus/compare/v4.18.0...v4.18.1) (2022-12-09)

# [4.18.0](https://github.com/unional/type-plus/compare/v4.17.0...v4.18.0) (2022-11-18)

### Features

- add extractFunction() ([1192e49](https://github.com/unional/type-plus/commit/1192e494e48b24a4d27ed68487f52eb27945709e))

# [4.17.0](https://github.com/unional/type-plus/compare/v4.16.0...v4.17.0) (2022-11-08)

### Features

- add ExtractFunction ([41083d0](https://github.com/unional/type-plus/commit/41083d09be70fde45e2b957cfe722f5ce72e513b))

# [4.16.0](https://github.com/unional/type-plus/compare/v4.15.2...v4.16.0) (2022-10-31)

### Features

- add `PromiseOrValue<T>` ([440d172](https://github.com/unional/type-plus/commit/440d172fcba1b0fa029f08b82ae9cba853617ddd))

## [4.15.2](https://github.com/unional/type-plus/compare/v4.15.1...v4.15.2) (2022-10-30)

### Bug Fixes

- improve Brand type ([9934d91](https://github.com/unional/type-plus/commit/9934d917e1d48876afcf9a40c7594a795881da47))

## [4.15.1](https://github.com/unional/type-plus/compare/v4.15.0...v4.15.1) (2022-10-30)

### Bug Fixes

- isType to work with undefined and symbol ([ca885b9](https://github.com/unional/type-plus/commit/ca885b9c9d70351e0a8135f61804847a84edc96d))
- update isType implemention ([5aaf0f5](https://github.com/unional/type-plus/commit/5aaf0f585dba1cb10fa2599377ce7a1ea4c0d59a))

# [4.15.0](https://github.com/unional/type-plus/compare/v4.14.1...v4.15.0) (2022-10-30)

### Bug Fixes

- adjust import type ([c84e5f5](https://github.com/unional/type-plus/commit/c84e5f5cf3041f7544d0ac49818ad3862c8d443c))

### Features

- add `RecordValue<R>` ([aafafb2](https://github.com/unional/type-plus/commit/aafafb2a37f7d3a16bdde3d0dc41807676937717))

## [4.14.1](https://github.com/unional/type-plus/compare/v4.14.0...v4.14.1) (2022-10-13)

### Bug Fixes

- improve pick and omit ([b7628cb](https://github.com/unional/type-plus/commit/b7628cbb1b5c9b005abca7abea62eb761170dd1c))
- keep prototype null-ness ([af54c8e](https://github.com/unional/type-plus/commit/af54c8e7cdd6097461ca59d50a211b98904d2ab0))

# [4.14.0](https://github.com/unional/type-plus/compare/v4.13.2...v4.14.0) (2022-10-10)

### Features

- support custom record ([846aff6](https://github.com/unional/type-plus/commit/846aff691a12053713a7afa14610772f418fbaa4))

## [4.13.2](https://github.com/unional/type-plus/compare/v4.13.1...v4.13.2) (2022-10-08)

### Bug Fixes

- loosen isType() validator to accept anything ([9f0c405](https://github.com/unional/type-plus/commit/9f0c405fff752394e3c8d6280a77074e3ec6468e))

## [4.13.1](https://github.com/unional/type-plus/compare/v4.13.0...v4.13.1) (2022-09-15)

### Bug Fixes

- add `EitherOrBoth` ([9637d1e](https://github.com/unional/type-plus/commit/9637d1ef1c47e896169aa2e73acdf4bb0ae11d3b))

# [4.13.0](https://github.com/unional/type-plus/compare/v4.12.1...v4.13.0) (2022-09-15)

### Features

- add EitherAnd ([128e834](https://github.com/unional/type-plus/commit/128e834444bb98142742496b1034455541ea5c2e))

## [4.12.1](https://github.com/unional/type-plus/compare/v4.12.0...v4.12.1) (2022-09-13)

### Bug Fixes

- update unpartial ([e461a9c](https://github.com/unional/type-plus/commit/e461a9cad778ebdba4972146a29be294d52b8a02))

# [4.12.0](https://github.com/unional/type-plus/compare/v4.11.3...v4.12.0) (2022-09-12)

### Features

- add IsNever<T> ([a688567](https://github.com/unional/type-plus/commit/a688567d6f60fda7c93e21c070aaaa4414436dc9))

## [4.11.3](https://github.com/unional/type-plus/compare/v4.11.2...v4.11.3) (2022-09-12)

### Bug Fixes

- Equal<A,B> with union types ([4ad548a](https://github.com/unional/type-plus/commit/4ad548a67a79b4ecd55d4b018ad6cff4108d5405))
- handle never case ([f8376ff](https://github.com/unional/type-plus/commit/f8376ff7c86a5c4bd8f0dfa7a878387a5e8cc325))

## [4.11.2](https://github.com/unional/type-plus/compare/v4.11.1...v4.11.2) (2022-09-01)

### Bug Fixes

- export unpartial ([c561fb2](https://github.com/unional/type-plus/commit/c561fb2ff88eb63e13d0fc1ab2e682af3133ada0))

## [4.11.1](https://github.com/unional/type-plus/compare/v4.11.0...v4.11.1) (2022-07-21)

### Bug Fixes

- re-release ([4f26fcd](https://github.com/unional/type-plus/commit/4f26fcdb964dae51b8f3105c6f847fb846b4ae5c))

# [4.11.0](https://github.com/unional/type-plus/compare/v4.10.2...v4.11.0) (2022-07-21)

### Features

- add `assertType.as<T>()` ([#188](https://github.com/unional/type-plus/issues/188)) ([520547f](https://github.com/unional/type-plus/commit/520547fc8f0a644dca2bda4115cc5b7691ebea09))

## [4.10.2](https://github.com/unional/type-plus/compare/v4.10.1...v4.10.2) (2022-06-15)

### Bug Fixes

- update deps ([46d9005](https://github.com/unional/type-plus/commit/46d90053b4d2693eb84c21fe4c3f2f803d19a2b0))

## [4.10.1](https://github.com/unional/type-plus/compare/v4.10.0...v4.10.1) (2022-06-12)

### Bug Fixes

- add cjs/package.json ([58b8463](https://github.com/unional/type-plus/commit/58b84638e6ac04740f1af52f067f0e1d22ffbed3))
- keep comments ([a184caa](https://github.com/unional/type-plus/commit/a184caada7da8c6751a5a2b94c0030714562112f))
