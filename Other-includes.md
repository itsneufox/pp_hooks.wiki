Most includes need nothing special. These do:

| Include | What to do |
|---|---|
| weapon-config | Use [`hook function`](Function-hooks#weapon-config) for `OnPlayerDamage` and `OnPlayerDamageDone`. A normal hook on them never runs. For `OnPlayerDeath`, use [`hook function WC_OnPlayerDeath`](Function-hooks#onplayerdeath) |
| nex-ac | Use [`hook late`](Examples#run-after-nex-ac) if your code has to run after it |
| YSI | Don't use y_hooks, see [Moving from y_hooks](Moving-from-y_hooks). y_va, y_iterate, y_inline and y_timers are tested and work |
| pp_va | Works. If you use its `___` spreads and get `Stack/heap collision`, add `#pragma dynamic 16384` to your script |

## Includes that call their own callbacks

If a hook on a callback of an include never runs, the include probably calls it directly, like weapon-config does. Search the include for the name of the callback:

```pawn
CallLocalFunction("OnSomething", "i", playerid); // use hook
OnSomething(playerid);                           // use hook function
```

---

[<kbd>← Examples</kbd>](Examples) [<kbd>Moving from y_hooks →</kbd>](Moving-from-y_hooks)
