The words used in this wiki, in plain language.

| Word | What it means |
|---|---|
| **Function** | A piece of code with a name, such as `GivePlayerXP(playerid, 10)` |
| **Native** | A function that the server or a plugin gives you, such as `SetPlayerHealth`. You call it, the server does it |
| **Public** | A function in your script that the server can call. It starts with `public` |
| **Callback** | A public that the server calls when something happens, such as `OnPlayerConnect`. Most start with `On` |
| **Hook** | Your code that runs when one of these is called |
| **Parameter** or **argument** | What goes between the `( )`, such as `playerid` |
| **`&` in front of a parameter** | If you change it, it also changes for the code that called |
| **Return**, **result** | What a function gives back, such as the 1 in `return 1;` |
| **Call directly** | Your script runs a function by its name: `GivePlayerXP(playerid, 10);` |
| **Include** | A file with code that you add to your script with `#include` |
| **Plugin** | A `.dll` or `.so` file that adds natives to the server |
| **ALS** | A way for includes to add code to your callbacks, with `#define OnPlayerConnect ...` |

---

[<kbd>← Troubleshooting</kbd>](Troubleshooting) [<kbd>Order →</kbd>](Order)
