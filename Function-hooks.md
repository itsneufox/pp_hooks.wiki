`hook function` runs your code when the script calls one of its own functions:

```pawn
stock GivePlayerXP(playerid, amount)
{
    gXP[playerid] += amount;
    return 1;
}
```

```pawn
#include <pp_hooks>
hook function GivePlayerXP(playerid, amount)
{
    printf("Player %d gets %d XP", playerid, amount);
    return HOOK_CONTINUE;
}
```

It works with a `stock`, a `public` or any other function in the script, also from includes.

> [!IMPORTANT]
> Needs pp_hooks v2.3.0.

## When to use it

A normal `hook` only runs when a callback is called from outside, such as by the server, a timer or `CallLocalFunction`. It doesn't see `OnPlayerDamage(playerid, ...);` in the code of the script. `hook function` is for those calls:

![Calls from outside the script run hook. Direct calls in the script run hook function](https://raw.githubusercontent.com/wiki/itsneufox/pp_hooks/images/outside-or-direct.svg)

| The function is called | Use |
|---|---|
| By the server, a timer or `CallLocalFunction` | [`hook`](Callbacks) |
| Directly, like `GivePlayerXP(playerid, 10);` | `hook function` |
| Both ways | One of each |

## Continue, stop and the result

The same as for [callbacks](Callbacks#continue-or-stop): `HOOK_CONTINUE` runs the next hook and then the function, and any other value stops and becomes the result.

To stop with any result, including 0, use `hook function ret`:

```pawn
#include <pp_hooks>
hook function ret GivePlayerXP(&ret, playerid, amount)
{
    if (IsPlayerInJail(playerid))
    {
        ret = 0;
        return HOOK_STOP;
    }
    return HOOK_CONTINUE;
}
```

## Early and late

```
hook early function  →  hook function  →  the function  →  hook late function
```

They work like [early and late hooks](Early-and-late-hooks) on callbacks, and late ones don't need PawnPlus v1.6. With `hook late function ret`, `ret` starts with what the function returned:

```pawn
#include <pp_hooks>
hook late function ret GetPlayerLevel(&ret, playerid)
{
    if (IsPlayerVIP(playerid))
    {
        ret++;
        return HOOK_STOP;
    }
    return HOOK_CONTINUE;
}
```

Late hooks don't run if an earlier hook stopped the function.

## Parameters

Write the same parameters as the function, without default values. Parameters with `&` and arrays can be changed, and the next hooks and the function see the change. Changing a normal one only changes it inside the hook.

## Weapon-config

weapon-config calls `OnPlayerDamage` directly, so a normal hook on it never runs. Put this after `#include <weapon-config>`:

```pawn
#include <pp_hooks>
hook function ret OnPlayerDamage(&ret, &playerid, &Float:amount, &issuerid, &WEAPON:weapon, &bodypart)
{
    // Nobody did it, for example when falling
    if (issuerid == INVALID_PLAYER_ID) return HOOK_CONTINUE;

    if (IsPlayerInSafeZone(playerid))
    {
        ret = 0; // no damage
        return HOOK_STOP;
    }
    if (weapon == WEAPON_DEAGLE) amount = 100.0;
    return HOOK_CONTINUE;
}
```

### OnPlayerDeath

weapon-config fakes the death of a player, and then calls `WC_OnPlayerDeath` and not `OnPlayerDeath`. Hook that name:

```pawn
#include <pp_hooks>
hook function WC_OnPlayerDeath(playerid, killerid, WEAPON:reason)
{
    SendDeathMessage(killerid, playerid, reason);
    return HOOK_CONTINUE;
}
```

## Good to know

* Hooks of the same kind run in the order they are included
* Calling the function inside its own hook runs the function itself, without the hooks. If you do that, use `ret` and `HOOK_STOP`, or it may run twice
* Only calls in the same script are hooked, not the ones in filterscripts
* `await` and `wait_ms` in a function hook also pause the code that called the function
* If a function returns a string or an array, always return `HOOK_CONTINUE`. A hook can't give that kind of result

---

[<kbd>← Filters</kbd>](Filters) [<kbd>Examples →</kbd>](Examples)
