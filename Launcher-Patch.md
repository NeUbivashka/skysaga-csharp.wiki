# Launcher Patch

Adds a "remember me" checkbox to the login panel of the Alpha 10 launcher. This is a change to the launcher only: the game client is not touched. Source: `Tools/launcher_patch`.

| File | Role |
|---|---|
| `SavedLogin.cs` | Helper compiled to `LauncherSavedLogin.dll`, namespace `LauncherSavedLogin`, class `SavedLogin` |
| `Patch/Program.cs` | Writes the calls into `Launcher.exe` with Mono.Cecil |

## Running it

```
Patch <original Launcher.exe> <LauncherSavedLogin.dll> <patched Launcher.exe>
```

`LauncherSavedLogin.dll` must stand next to the patched launcher. A launcher that already calls `SavedLogin` is refused.

## What the patch changes

Both changes are in the class `Launcher.Main`.

| Method | Change |
|---|---|
| `Window_Loaded` | Before its only return: `SavedLogin.Attach(panelLogin, txtUsername, txtPassword)` |
| `OnInitialLoginComplete` | At its start: `SavedLogin.LoginFinished(<first argument>, txtUsername, txtPassword)` |

## What the helper does

`Attach` adds the checkbox to the login panel (column 2, row 0, width 104, font size 16) and moves the panel 50 units left. When a saved login exists, it fills both fields.

`LoginFinished` runs after a login. On success with the checkbox set it saves the login.

The file is `SkySagaLauncher/login.dat` under the `ApplicationData` folder. It holds the user name and password separated by a line feed, encrypted with `ProtectedData` (DPAPI) for the current Windows user and an entropy value in the helper, so it cannot be read by another Windows user or on another computer.
