**A hook runs your code when something happens in the server. Every file can have its own.**

![Without hooks, one file does everything when a player joins. With hooks, every file has its own part](https://raw.githubusercontent.com/wiki/itsneufox/pp_hooks/images/what-is-a-hook.svg)

This one welcomes every player who joins. You can put it in any file of your script, and you don't need a `public OnPlayerConnect`:

```pawn
#include <pp_hooks>
hook OnPlayerConnect(playerid)
{
    SendClientMessage(playerid, -1, "Welcome!");
    return HOOK_CONTINUE;
}
```

## Why use hooks?

Without hooks, everything that happens when a player joins is in one big `OnPlayerConnect`: accounts, cars, admins, houses. With hooks, each system has its own file with its own `OnPlayerConnect`. To remove a system, you remove its file. If you already have publics, they keep working.

## Start here

1. [Installation](Installation)
2. [Your first hook](Your-first-hook)
3. [Which hook to use](Which-hook-to-use)

That's enough to begin. Read the other pages when you need them.

* Don't know a word? See [Words](Words)
* Something doesn't work? See [Troubleshooting](Troubleshooting)
* Want code to copy? See [Examples](Examples)

---

[<kbd>Installation →</kbd>](Installation)

> [!WARNING]
> An LLM helped write this wiki. A human corrected and reviewed it.
