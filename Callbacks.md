```pawn
#include <pp_hooks>
hook OnPlayerConnect(playerid)
{
    SendClientMessage(playerid, -1, "Welcome!");
    return HOOK_CONTINUE;
}
```

You can hook the same callback many times, in different files. The hooks run in the order they are included.

**You don't need a `public OnPlayerConnect`.** If your script has one, it still works and runs after the hooks. This wiki calls it "the callback".

## Continue or stop

End every hook with one of these:

* `return HOOK_CONTINUE;` lets the next hook run, and then the callback. **This is what you want most of the time**
* `return HOOK_STOP;` stops here. The other hooks and the callback don't run

| Return | What happens | The callback returns |
|---|---|---|
| `HOOK_CONTINUE` (0) | The rest runs | What the callback itself returns |
| `HOOK_STOP` (1) | Nothing else runs | 1 |
| Any other value | Nothing else runs | That value |

This is different from y_hooks, where `return 1` continues.

**Be careful when you move an existing callback into a hook:** `return 0` doesn't make the callback return 0, it only continues. For example, `return 0` in `OnPlayerUpdate` normally stops the player from being synced, but in a plain hook it does nothing. Use `hook ret` for that.

## Choosing the result

`HOOK_STOP` doesn't mean "block". It makes the callback return 1, and what that does depends on the callback:

| Callback | 0 | 1 |
|---|---|---|
| `OnPlayerText` | Hides the message | Shows the message |
| `OnPlayerUpdate` | The player isn't synced | Normal |
| `OnPlayerRequestSpawn` | The player can't spawn | Normal |
| `OnPlayerWeaponShot` | The shot does no damage | Normal |
| `OnPlayerDamage` (weapon-config) | No damage | Normal |
| `OnPlayerCommandText` | Unknown command | The command was handled |

To return 0 from a hook, use `hook ret`.

It has an extra parameter, `&ret`. Put the result in `ret`, and return `HOOK_STOP` to use it:

```pawn
#include <pp_hooks>
hook ret OnPlayerUpdate(&ret, playerid)
{
    if (IsPlayerCheating(playerid))
    {
        ret = 0; // OnPlayerUpdate returns 0: the player is not synced
        return HOOK_STOP;
    }
    return HOOK_CONTINUE; // ret is not used
}
```

## Reading and changing the arguments

A hook gets the same arguments as the callback. Changing a normal one, such as `playerid`, only changes it inside the hook. If the callback has a parameter with `&`, write the `&` in the hook too: changing it also changes it for the next hooks and the callback.

## Callbacks that only exist as hooks

You can hook a callback that isn't in your script. If every hook continues, the result is then 1.

For these it's 0, because 1 would keep the other scripts on the server from getting them:

* `OnPlayerCommandText`, `OnRconCommand`, `OnDialogResponse`, `OnIncomingConnection`
* `OnPlayerClickTextDraw`, `OnPlayerClickPlayerTextDraw`, `OnPlayerClickMap`, `OnPlayerClickPlayer`
* `OnPlayerTakeDamage`, `OnPlayerGiveDamage`, `OnPlayerGiveDamageActor`, `OnVehicleDamageStatusUpdate`
* `OnPlayerEditObject`, `OnPlayerEditAttachedObject`, `OnPlayerSelectObject`

For your own callbacks you can choose another value (without a semicolon, and with the full callback name):

```pawn
DEFINE_HOOK_RETURN(OnPlayerPressButton, 0)
```

See also [early and late hooks](Early-and-late-hooks).

---

[<kbd>← Which hook to use</kbd>](Which-hook-to-use) [<kbd>Early and late hooks →</kbd>](Early-and-late-hooks)
