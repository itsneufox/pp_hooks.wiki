You don't need this page to use pp_hooks. These are extras.

## Short names

Long callback names can be shortened, for example `OnPlayerEnterDynArea` for `OnPlayerEnterDynamicArea`:

| Short | Long | Short | Long |
|---|---|---|---|
| `CP` | `Checkpoint` | `TD` | `TextDraw` |
| `Cnt` | `Container` | `Upd` | `Update` |
| `Inv` | `Inventory` | `Obj` | `Object` |
| `Dyn` | `Dynamic` | `Cmd` | `Command` |

Only one short name per callback is replaced. They don't work in `hook function`: write the full name there. Add your own with `DEFINE_HOOK_REPLACEMENT(Something, Smt)`, also without a semicolon.

## Default results

`DEFINE_HOOK_RETURN(OnSomething, 0)` sets what a callback returns if it [only exists as hooks](Callbacks#callbacks-that-only-exist-as-hooks).

## Defines

Define these before the first include:

* `PP_DEFAULT_PUBLIC_HOOK_METHOD`: the PawnPlus handler type used by `hook` (default: `handler_default`)
* `PPHOOKS_WAIT_TICK`: wait one tick before setting up the hooks

---

[<kbd>← Order</kbd>](Order)
