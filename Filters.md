A filter changes what goes into a native, or what comes out of it. The native still runs by itself, so you don't have to call it.

```
your script calls SetPlayerHealth(playerid, 150.0)
   ↓
hook filter        change the arguments, or stop the native
   ↓
the native runs
   ↓
hook filter out    change the result
   ↓
your script gets the result
```

Filters apply to calls from every script on the server, filterscripts too. If the native doesn't exist the filter is ignored, with a message in the log.

## Before the native

`hook filter` runs before the native. This one makes sure that nobody gets more than 100 health:

```pawn
#include <pp_hooks>
hook filter SetPlayerHealth(&result, &playerid, &Float:health)
{
    if (health > 100.0) health = 100.0;
    return HOOK_CONTINUE;
}
```

To stop the native from running, return `HOOK_STOP`. The script that called it gets `result` instead. This one blocks skin 74:

```pawn
#include <pp_hooks>
hook filter SetPlayerSkin(&result, &playerid, &skinid)
{
    if (skinid != 74) return HOOK_CONTINUE;
    result = 0;
    return HOOK_STOP;
}
```

## After the native

`hook filter out` runs after the native. `result` is what the native returned, here the ID of the new vehicle:

```pawn
#include <pp_hooks>
hook filter out CreateVehicle(&result, &modelid)
{
    printf("Vehicle %d has model %d", result, modelid);
    return HOOK_CONTINUE;
}
```

To change the result, change `result`. `HOOK_STOP` isn't needed for that.

## Parameters

Parameters are written a bit differently in a filter:

1. `&result` always comes first, even if you don't use it
2. After it come the arguments of the native, with a `&` in front. The `&` is what lets you change them

| In the native | In a filter |
|---|---|
| `playerid` | `&playerid` |
| `Float:x` | `&Float:x` |
| `const text[]`, `name[]` | The same |
| `&Float:x` | `Float:x[1]`, used as `x[0]` |

The last row is for natives that give something back through their arguments, such as `GetPlayerPos`. There you write `x[1]` and use `x[0]`:

```pawn
#include <pp_hooks>
hook filter out GetPlayerPos(&result, &playerid, Float:x[1], Float:y[1], Float:z[1])
{
    z[0] += 1.0;
    return HOOK_CONTINUE;
}
```

* You can leave out arguments at the end, like in `CreateVehicle` above
* A filter with a parameter that isn't written like this is ignored, with a message in the log
* Arrays that aren't strings only work if the native is called from the script that has the filter

## Using PawnPlus directly

`hook filter` does the same as `pawn_add_filter`, without the format string and the registration. Without pp_hooks, the health filter is:

```pawn
public OnGameModeInit()
{
    pawn_add_filter("SetPlayerHealth", "if", "HealthFilter", filter_in);
    return 1;
}

forward HealthFilter(&result, &playerid, &Float:health);
public HealthFilter(&result, &playerid, &Float:health)
{
    if (health > 100.0) health = 100.0;
    return 0;
}
```

`hook filter out` is the same with `filter_out`.

---

[<kbd>← Native hooks</kbd>](Native-hooks) [<kbd>Function hooks →</kbd>](Function-hooks)
