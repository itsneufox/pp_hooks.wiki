**Not sure? Use `hook`.** It's the right one most of the time.

## What do you want to hook?

| | For example | Use |
|---|---|---|
| Something happens in the server | `OnPlayerConnect`, `OnPlayerText`, a timer | [`hook`](Callbacks) |
| A native is used | `SetPlayerHealth`, `GivePlayerMoney` | [`hook filter`](Filters) |
| Your script uses its own function | `GivePlayerXP(playerid, 10);` | [`hook function`](Function-hooks) |

Don't know these words? See [Words](Words).

## More choices for callbacks

| I want to | Use |
|---|---|
| Choose what the callback returns, for example to block a chat message | [`hook ret`](Callbacks#choosing-the-result) |
| Run before every other hook | [`hook early`](Early-and-late-hooks#early) |
| Run after the callback, and after includes such as nex-ac | [`hook late`](Early-and-late-hooks#late) |
| Change what the callback returned | [`hook late ret`](Early-and-late-hooks#changing-the-result) |

## More choices for natives

| I want to | Use |
|---|---|
| Change or check the arguments | [`hook filter`](Filters#before-the-native) |
| Stop the native from running | [`hook filter`](Filters#before-the-native), with `HOOK_STOP` |
| Change or use what the native returned | [`hook filter out`](Filters#after-the-native) |
| Replace the native, or run code both before and after it | [`hook native`](Native-hooks) |

## More choices for functions

| I want to | Use |
|---|---|
| Stop the function and choose what it returns | [`hook function ret`](Function-hooks#continue-stop-and-the-result) |
| Run before every other hook, or after the function | [`hook early function`, `hook late function`](Function-hooks#early-and-late) |

---

[<kbd>← Your first hook</kbd>](Your-first-hook) [<kbd>Callbacks →</kbd>](Callbacks)
