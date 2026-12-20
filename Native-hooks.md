A native hook replaces a native with your own function:

```pawn
#include <pp_hooks>
hook native SetPlayerPos(playerid, Float:x, Float:y, Float:z)
{
    return SetPlayerPos(playerid, x, y, z + 1.0);
}
```

Now every `SetPlayerPos` puts the player 1 unit higher.

Inside the hook, call the native by its own name to run the real one, and return its result. If you don't call it, it doesn't run, and the script gets what your hook returns.

* If there are more hooks on the same native, calling it runs the next hook first. See [Order](Order)
* Native hooks apply to calls from every script on the server, filterscripts too
* If the native doesn't exist the hook is ignored, with a message in the log

To only change an argument or the result, a [filter](Filters) is simpler.

---

[<kbd>← Early and late hooks</kbd>](Early-and-late-hooks) [<kbd>Filters →</kbd>](Filters)
