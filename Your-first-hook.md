Do this after the [installation](Installation). It takes about 5 minutes.

## 1. Make a hook

Make a new file called `welcome.pwn` in your `gamemodes` folder, and put this in it:

```pawn
#include <pp_hooks>
hook OnPlayerConnect(playerid)
{
    SendClientMessage(playerid, -1, "1. Hello from the hook");
    return HOOK_CONTINUE;
}
```

## 2. Include it in a gamemode

Make `mymode.pwn` in the same folder:

```pawn
#include <open.mp>
#include "welcome.pwn"

main() {}

public OnPlayerConnect(playerid)
{
    SendClientMessage(playerid, -1, "2. Hello from the gamemode");
    return 1;
}
```

On SA-MP, write `#include <a_samp>` instead of `#include <open.mp>`.

## 3. Try it

Compile `mymode.pwn`, start the server with it, and join. You see this in the chat:

```
1. Hello from the hook
2. Hello from the gamemode
```

**The hook runs first, and then the gamemode.** Both have an `OnPlayerConnect`, and they don't get in each other's way.

## 4. Stop the rest

In `welcome.pwn`, change `HOOK_CONTINUE` to `HOOK_STOP`. Compile, restart the server and join again:

```
1. Hello from the hook
```

The second line is gone. These are the two things a hook can return:

| Write | What happens |
|---|---|
| `return HOOK_CONTINUE;` | The rest runs too. **Almost always use this one** |
| `return HOOK_STOP;` | Nothing else runs |

Change it back to `HOOK_CONTINUE` before you go on.

## 5. Use only hooks

You don't need the `public OnPlayerConnect`. Move its code to a hook in a new file, `rules.pwn`:

```pawn
#include <pp_hooks>
hook OnPlayerConnect(playerid)
{
    SendClientMessage(playerid, -1, "2. Hello from another file");
    return HOOK_CONTINUE;
}
```

Now `mymode.pwn` only has to include the files:

```pawn
#include <open.mp>
#include "welcome.pwn"
#include "rules.pwn"

main() {}
```

```
1. Hello from the hook
2. Hello from another file
```

**The file you include first runs first.** This is how most people use hooks: one file for each system, and a small gamemode that includes them.

## Remember

1. `#include <pp_hooks>` right above **every** hook, also if there are more in the same file
2. `return HOOK_CONTINUE;` at the end
3. Only use `HOOK_STOP` if nothing else may run

## I already have a gamemode with publics

They keep working. The hooks run first, and then your `public OnPlayerConnect`. You can move your code into hooks bit by bit, or leave it as it is.

Be careful when you move code: `return 1` in a hook means stop. Change it to `return HOOK_CONTINUE;`.

---

[<kbd>← Installation</kbd>](Installation) [<kbd>Which hook to use →</kbd>](Which-hook-to-use)
