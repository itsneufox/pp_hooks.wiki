pp_hooks and y_hooks can't be used together, so move all hooks at once.

## Return values

This is the most important difference. In y_hooks `return 1` continues, but in pp_hooks it **stops**. A hook that still ends in `return 1` keeps the other hooks and the callback from running.

| y_hooks | pp_hooks |
|---|---|
| `return 0` or `return 1` | `return HOOK_CONTINUE` |
| `return ~1` | `return HOOK_STOP` |
| `return ~0` | `hook ret`, with `ret = 0` and `return HOOK_STOP` |

`Y_HOOKS_CONTINUE_RETURN_0`, `Y_HOOKS_CONTINUE_RETURN_1`, `Y_HOOKS_BREAK_RETURN_0` and `Y_HOOKS_BREAK_RETURN_1` are the long names of `0`, `1`, `~0` and `~1`.

In y_hooks, 0 and 1 both continue, and the number only matters if that hook is the last thing that runs. When a pp_hooks hook continues, the result comes from the callback. If the script doesn't have that callback, it's the [default result](Callbacks#callbacks-that-only-exist-as-hooks), usually 1.

So if your hook returned 0 to block something, such as a chat message in `OnPlayerText`, use `hook ret`:

```pawn
#include <pp_hooks>
hook ret OnPlayerText(&ret, playerid, text[])
{
    if (IsPlayerMuted(playerid))
    {
        ret = 0;
        return HOOK_STOP;
    }
    return HOOK_CONTINUE;
}
```

## Includes

Write `#include <pp_hooks>` before every hook, not once per file:

```pawn
#include <pp_hooks>
hook OnPlayerConnect(playerid)
{
    return HOOK_CONTINUE;
}

#include <pp_hooks>
hook OnPlayerDisconnect(playerid, reason)
{
    return HOOK_CONTINUE;
}
```

## Hooking functions

`hook native` replaces a native. Call the native by its own name to continue, where y_hooks uses `continue(...)`. For functions written in Pawn, use [`hook function`](Function-hooks). There you don't call the function yourself: return `HOOK_CONTINUE` and it runs after the hook.

---

[<kbd>← Other includes</kbd>](Other-includes) [<kbd>Troubleshooting →</kbd>](Troubleshooting)
