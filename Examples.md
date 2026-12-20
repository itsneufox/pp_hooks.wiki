From easy to advanced. Functions such as `IsPlayerMuted` stand for your own code.

* [Block the chat of muted players](#block-the-chat-of-muted-players)
* [Block commands in jail](#block-commands-in-jail)
* [Hook a timer](#hook-a-timer)
* [Make your own callback](#make-your-own-callback)
* [Run after nex-ac](#run-after-nex-ac)
* [Block team damage with weapon-config](#block-team-damage-with-weapon-config)
* [Tell the script when a virtual world changes](#tell-the-script-when-a-virtual-world-changes)
* [Protect admins from kicks](#protect-admins-from-kicks)
* [Keep track of money](#keep-track-of-money)

## Block the chat of muted players

`hook early` runs before the other hooks, so they don't see the message. `ret = 0` keeps it out of the chat:

```pawn
#include <pp_hooks>
hook early ret OnPlayerText(&ret, playerid, text[])
{
    if (IsPlayerMuted(playerid))
    {
        ret = 0;
        return HOOK_STOP;
    }
    return HOOK_CONTINUE;
}
```

## Block commands in jail

1 tells the server that the command was handled, so `HOOK_STOP` is enough here. The command doesn't run, and there is no "unknown command" message:

```pawn
#include <pp_hooks>
hook OnPlayerCommandText(playerid, cmdtext[])
{
    if (IsPlayerInJail(playerid))
    {
        SendClientMessage(playerid, -1, "You can't use commands in jail.");
        return HOOK_STOP;
    }
    return HOOK_CONTINUE;
}
```

This is for commands in `OnPlayerCommandText`. Command includes often have their own callback for this.

## Hook a timer

The server calls the function of a timer, so you can hook it like a callback. Here a script heals players every second:

```pawn
forward HealPlayer(playerid);
public HealPlayer(playerid)
{
    new Float:health;
    GetPlayerHealth(playerid, health);
    SetPlayerHealth(playerid, health + 1.0);
    return 1;
}

// SetTimerEx("HealPlayer", 1000, true, "i", playerid);
```

Another file can skip the healing during an event, without changing the timer:

```pawn
#include <pp_hooks>
hook HealPlayer(playerid)
{
    if (IsPlayerInEvent(playerid)) return HOOK_STOP;
    return HOOK_CONTINUE;
}
```

* `HOOK_STOP` only skips this run. A repeating timer tries again next time
* It works with [pp_timers](https://github.com/itsneufox/pp_timers) too
* The hook doesn't run if the script calls the function directly, like `HealPlayer(playerid);`. Use [`hook function`](Function-hooks) for that

## Make your own callback

One file says that something happened, and other files react to it. They don't need to know about each other:

```pawn
forward OnPlayerLevelUp(playerid, level);

stock SetPlayerLevel(playerid, level)
{
    SetPlayerScore(playerid, level);
    CallLocalFunction("OnPlayerLevelUp", "ii", playerid, level);
}
```

```pawn
// rewards.inc
#include <pp_hooks>
hook OnPlayerLevelUp(playerid, level)
{
    GivePlayerMoney(playerid, level * 1000);
    return HOOK_CONTINUE;
}

// messages.inc
#include <pp_hooks>
hook OnPlayerLevelUp(playerid, level)
{
    new text[64];
    format(text, sizeof text, "You are now level %d!", level);
    SendClientMessage(playerid, -1, text);
    return HOOK_CONTINUE;
}
```

Use `CallLocalFunction` to call it. No `public OnPlayerLevelUp` is needed.

## Run after nex-ac

nex-ac adds its code to your callbacks, so a normal hook runs before it. `hook late` runs after it:

```pawn
#include <pp_hooks>
hook late OnPlayerConnect(playerid)
{
    // nex-ac has set up the player by now
    TogglePlayerSpectating(playerid, true);
    return HOOK_CONTINUE;
}
```

This needs [PawnPlus v1.6](https://github.com/IS4Code/PawnPlus/releases/tag/v1.6) or newer.

## Block team damage with weapon-config

weapon-config calls `OnPlayerDamage` directly, so this needs `hook function`. Put it after `#include <weapon-config>`:

```pawn
#include <pp_hooks>
hook function ret OnPlayerDamage(&ret, &playerid, &Float:amount, &issuerid, &WEAPON:weapon, &bodypart)
{
    // Nobody did it, for example when falling
    if (issuerid == INVALID_PLAYER_ID) return HOOK_CONTINUE;

    new team = GetPlayerTeam(playerid);
    if (issuerid != playerid && team != NO_TEAM && team == GetPlayerTeam(issuerid))
    {
        ret = 0; // no damage
        return HOOK_STOP;
    }
    return HOOK_CONTINUE;
}
```

See [Function hooks](Function-hooks).

## Tell the script when a virtual world changes

A filter runs before the native, so the old world is still there to compare with:

```pawn
forward OnPlayerVirtualWorldChange(playerid, newworld, oldworld);

#include <pp_hooks>
hook filter SetPlayerVirtualWorld(&result, &playerid, &worldid)
{
    new old = GetPlayerVirtualWorld(playerid);
    if (worldid != old)
    {
        CallLocalFunction("OnPlayerVirtualWorldChange", "iii", playerid, worldid, old);
    }
    return HOOK_CONTINUE;
}
```

## Protect admins from kicks

This works for every `Kick` on the server, including the ones in includes and filterscripts. `result = 0` tells them that the kick failed:

```pawn
#include <pp_hooks>
hook filter Kick(&result, &playerid)
{
    if (IsPlayerConnected(playerid) && IsPlayerAdmin(playerid))
    {
        printf("Kick of admin %d blocked", playerid);
        result = 0;
        return HOOK_STOP;
    }
    return HOOK_CONTINUE;
}
```

`IsPlayerAdmin` is for RCON admins. Use your own function if you have an admin system.

## Keep track of money

The server remembers what it gave, to compare with what the client says. The first filter changes the amount, and the second one runs after the native and saves it:

```pawn
new gMoney[MAX_PLAYERS];

#include <pp_hooks>
hook OnPlayerConnect(playerid)
{
    gMoney[playerid] = 0;
    return HOOK_CONTINUE;
}

// VIPs earn double
#include <pp_hooks>
hook filter GivePlayerMoney(&result, &playerid, &money)
{
    if (money > 0 && IsPlayerVIP(playerid)) money *= 2;
    return HOOK_CONTINUE;
}

#include <pp_hooks>
hook filter out GivePlayerMoney(&result, &playerid, &money)
{
    if (result) gMoney[playerid] += money;
    return HOOK_CONTINUE;
}

#include <pp_hooks>
hook filter out ResetPlayerMoney(&result, &playerid)
{
    if (result) gMoney[playerid] = 0;
    return HOOK_CONTINUE;
}
```

This also counts money given by filterscripts. When you compare it with `GetPlayerMoney`, allow for a short delay until the client has updated.

---

[<kbd>← Function hooks</kbd>](Function-hooks) [<kbd>Other includes →</kbd>](Other-includes)
