Search this page for the message you see (`Ctrl+F`).

## The compiler gives an error

| Message | How to fix it |
|---|---|
| `cannot read from file: "pp_hooks"` | `pp_hooks.inc` isn't in your include folder. See [Installation](Installation) |
| `cannot read from file: "pp_unique"` | You also need [pp_unique](https://github.com/itsneufox/pp_unique/releases/latest) |
| `cannot read from file: "PawnPlus"` | You also need `PawnPlus.inc` from [PawnPlus](https://github.com/IS4Code/PawnPlus/releases/latest) |
| `symbol already defined: "@pH_..."` | `#include <pp_hooks>` is missing above a hook. Every hook needs its own |
| `invalid function or declaration` on the line of a hook | The same: `#include <pp_hooks>` is missing above it |
| `start of function body without function header` | There is a `;` after the `)` of the hook. Remove it |
| `undefined symbol "ret"` | You use `ret` in a plain `hook`. Write `hook ret Name(&ret, ...)` |
| `undefined symbol` with the name of a function | The name after `hook function` is wrong, or the function doesn't exist |
| `Not compatible with y_hooks` | Use pp_hooks or y_hooks, not both. See [Moving from y_hooks](Moving-from-y_hooks) |

## The log has a message

| Message | What it means |
|---|---|
| `Function not registered: ...` | The PawnPlus plugin isn't loaded. See [Installation](Installation) |
| `` `hook late` needs PawnPlus v1.6 or newer `` | PawnPlus is too old. The late hooks on callbacks are ignored |
| ``Native `...` does not exist: its hook is ignored`` | The name is wrong, or the plugin or component with this native isn't loaded |
| ``Filter on `...` is ignored`` | A [parameter](Filters#parameters) isn't written correctly |
| `pp_public_min_index forced to 0` | Nothing is wrong. pp_hooks works around an incompatibility with SAMPGDK |

## My hook never runs

Check these from top to bottom:

1. Is the file with the hook included in your gamemode?
2. Is the name right? `hook OnPlayerConect` gives no error, it just never runs
3. Does another hook on the same callback return `HOOK_STOP` or 1? Then the ones after it don't run
4. Is it a callback of an include, like `OnPlayerDamage` of weapon-config? Use [`hook function`](Function-hooks), and see [Other includes](Other-includes)
5. Do you use weapon-config, and is it `OnPlayerDeath`? Hook [`WC_OnPlayerDeath`](Function-hooks#onplayerdeath) instead
6. Does a word in the name match a [short name](Options#short-names)? It may have been replaced

## My callback doesn't run anymore

A hook returns `HOOK_STOP` or 1. Both stop everything after it. Return `HOOK_CONTINUE` instead.

## `return 0` in a hook does nothing

0 is the same as `HOOK_CONTINUE`. To make the callback return 0, use [`hook ret`](Callbacks#choosing-the-result).

## The parameters have strange values

In a `hook ret`, the first parameter must be `&ret`. If you forget it, the compiler says nothing, but `playerid` and all the others are wrong:

```pawn
hook ret OnPlayerText(playerid, text[])       // wrong
hook ret OnPlayerText(&ret, playerid, text[]) // right
```

In a `hook filter`, the first one must be [`&result`](Filters#parameters).

## It still doesn't work

[Open an issue](https://github.com/itsneufox/pp_hooks/issues) with the code of your hook and the message you get.

---

[<kbd>← Moving from y_hooks</kbd>](Moving-from-y_hooks) [<kbd>Words →</kbd>](Words)
