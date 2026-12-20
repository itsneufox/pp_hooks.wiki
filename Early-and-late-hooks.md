Normal hooks run before the callback, in the order they are included. With `early` and `late` you can choose another moment:

![Order: hook early, hook, your public, hook late. If one returns HOOK_STOP, the ones after it do not run](https://raw.githubusercontent.com/wiki/itsneufox/pp_hooks/images/hook-order.svg)

> [!IMPORTANT]
> `hook late` on callbacks needs [PawnPlus v1.6](https://github.com/IS4Code/PawnPlus/releases/tag/v1.6) or newer. On older versions, late hooks on callbacks are ignored, with a message in the log. Everything else works.

## Early

`hook early` runs before the other hooks, even the ones included before it:

```pawn
#include <pp_hooks>
hook early OnPlayerConnect(playerid)
{
    print("This runs first");
    return HOOK_CONTINUE;
}
```

## Late

`hook late` runs after the callback. Use it when another include has to do its work first.

Many includes, such as nex-ac, add their code to your callback with `#define OnPlayerConnect ...`. This is called ALS. That code runs as part of the callback, so a normal hook runs before it, and a late hook after it:

```pawn
#include <pp_hooks>
hook late OnPlayerConnect(playerid)
{
    // nex-ac has set up the player by now
    TogglePlayerSpectating(playerid, true);
    return HOOK_CONTINUE;
}
```

Good to know about late hooks:

* Run whatever the callback returned, but not if an earlier hook stopped it
* Can return `HOOK_STOP` or another value to stop the late hooks after them. That value becomes the result
* Run when the callback pauses for the first time, if it uses `await` or `wait_ticks`
* Also run if the callback stopped with a runtime error

## Changing the result

To change the result of the callback, use `hook late ret`. `ret` starts with what the callback returned, and is only used if you return `HOOK_STOP`:

```pawn
#include <pp_hooks>
hook late ret OnPlayerText(&ret, playerid, text[])
{
    if (ret && IsPlayerMuted(playerid))
    {
        ret = 0;
        return HOOK_STOP;
    }
    return HOOK_CONTINUE;
}
```

`early` and `late` also work for natives, see [Order](Order), and for [functions](Function-hooks#early-and-late).

---

[<kbd>← Callbacks</kbd>](Callbacks) [<kbd>Native hooks →</kbd>](Native-hooks)
