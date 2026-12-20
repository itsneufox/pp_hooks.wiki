You only need this page if you have several hooks on the same callback, function or native.

## Callbacks

```
hook early  →  hook  →  the callback  →  hook late
```

Hooks of the same kind run in the order they are included. Code that other includes add with ALS runs as part of the callback.

`ret` is written last: `hook early ret`, `hook late ret`.

## Functions

```
hook early function  →  hook function  →  the function  →  hook late function
```

Like callbacks, hooks of the same kind run in the order they are included.

## Natives

Hooks on natives work the other way around: **the last one included runs first**.

```
the script calls the native
   ↓
hook early filter,  hook early native
   ↓
hook filter,        hook native
   ↓
hook late filter,   hook late native
   ↓
the native runs
   ↓
hook late filter out
   ↓
hook filter out
   ↓
hook early filter out
   ↓
the script gets the result
```

`filter out` runs on the way back, so there everything is reversed: late ones come first, and the first one included runs before the last one.

## If something stops

A filter stops with `HOOK_STOP`, and a native hook stops by not calling the native. Then the native and all hooks before it that haven't run yet are skipped.

On the way back, only these `filter out` hooks still run:

* The ones of an earlier kind. If a normal `hook filter` stops, `hook early filter out` still runs, but `hook late filter out` doesn't
* The ones of the same kind that were included after the hook that stopped

---

[<kbd>← Words</kbd>](Words) [<kbd>Options →</kbd>](Options)
