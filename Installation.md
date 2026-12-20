You need three things: a plugin and two includes.

## 1. Download

| Download | Take these files |
|---|---|
| [PawnPlus](https://github.com/IS4Code/PawnPlus/releases/latest) | `PawnPlus.inc`, and `PawnPlus.dll` (Windows) or `PawnPlus.so` (Linux) |
| [pp_unique](https://github.com/itsneufox/pp_unique/releases/latest) | `pp_unique.inc` from the zip |
| [pp_hooks](https://github.com/itsneufox/pp_hooks/releases/latest) | `pp_hooks.inc` from the zip |

## 2. Put the files in the right folder

| File | open.mp | SA-MP |
|---|---|---|
| The three `.inc` files | `qawno/include` | `pawno/include` |
| `PawnPlus.dll` or `PawnPlus.so` | `plugins` | `plugins` |

## 3. Turn on the plugin

### open.mp

`config.json` is the settings file of your server, in the same folder as `omp-server`. Open it and search for `legacy_plugins`. You find this:

```json
"pawn": {
    "legacy_plugins": [],
```

Write `"PawnPlus"` between the `[ ]`:

```json
"pawn": {
    "legacy_plugins": ["PawnPlus"],
```

Don't change anything else, and keep the comma at the end. If there are other plugins already, put a comma between them: `["mysql", "PawnPlus"]`.

### SA-MP

Add `PawnPlus` to the `plugins` line in `server.cfg`. On Linux, write `PawnPlus.so`:

```
plugins PawnPlus
```

## 4. Check that it works

Start the server and look for PawnPlus in the log. If you see `Function not registered`, the server didn't load the plugin: go back to steps 2 and 3.

Now make [your first hook](Your-first-hook).

## Versions

| Feature | Needs |
|---|---|
| `hook late` on callbacks | PawnPlus v1.6 or newer |
| `hook function` | Version 3.10.10 or newer of the compiler |
| Everything else | PawnPlus v1.5.3 or newer |

pp_hooks can't be used together with YSI's y_hooks. See [Moving from y_hooks](Moving-from-y_hooks).

---

[<kbd>← Home</kbd>](Home) [<kbd>Your first hook →</kbd>](Your-first-hook)
