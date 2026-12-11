<p align="center">
  <img src="rivet-banner.png" alt="Rivet" width="100%">
</p>

<p align="center">
  <b>Package manager for browser console apps, with Xcode and language extensions.</b><br>
  <sub>Paste once. Install anything. Keep it between sessions.</sub>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-3.20-ff5a1f?style=for-the-badge&labelColor=1b1b1f">
  <img alt="platform" src="https://img.shields.io/badge/runs_in-devtools_console-1b1b1f?style=for-the-badge">
  <img alt="ui" src="https://img.shields.io/badge/toggle-right_shift-1b1b1f?style=for-the-badge">
  <img alt="style" src="https://img.shields.io/badge/ui-flat_unity_style-1b1b1f?style=for-the-badge">
</p>

---

## What Rivet is

Rivet is a package manager that lives inside the browser console. Paste `Rivet.Loader` into DevTools and you get a full app shelf: install packages from a catalog, drop in a `.txt` file, or paste a script straight in. Installed scripts are stored locally and come back the next time you paste the loader.

It is built for console apps like GearShift, Overdrive and friends, with a flat Unity-style interface and no gradients anywhere.

## Highlights

| Feature | What it does |
|---|---|
| **Catalog installs** | Browse a built-in catalog and add packages without touching code. |
| **Three ways to add** | Pick a `.txt` file, paste a script, or install from the catalog. |
| **Persistent shelf** | Everything you install is kept in local storage and restored on next launch. |
| **Extension system** | Extensions declare what they need, so language packs hook into Xcode automatically. |

## Quick start

1. Open DevTools on any page (`F12` or `Ctrl` + `Shift` + `I`).
2. Paste the contents of [`Rivet.Loader`](Rivet.Loader) into the console and hit enter.
3. Press <kbd>Right Shift</kbd> to show or hide the Rivet window.
4. Open **Add extension** and either drop a `.txt` package, paste a script, or install from the catalog.

> If Chrome blocks pasting, type `allow pasting` in the console first.

## Included packages

| Package | Kind | What it does |
|---|---|---|
| [`xcode (1).txt`](<xcode (1).txt>) | App | Script workspace with the RelayPoint loading screen. <kbd>Shift</kbd> hides it, <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd> opens the command palette. |
| [`SonaVelle.Loader`](SonaVelle.Loader) | App | Console executor with tabs, snippets and saved scripts. <kbd>Esc</kbd> opens the menu, <kbd>Insert</kbd> toggles the window, <kbd>Ctrl</kbd> + <kbd>Enter</kbd> runs. |
| [`lua (1).txt`](<lua (1).txt>) | Extension | Runs Lua inside Xcode through Fengari. Needs Xcode and internet. |
| [`python (1).txt`](<python (1).txt>) | Extension | Runs Python inside Xcode through Pyodide. Needs Xcode and internet. |
| [`typescript (1).txt`](<typescript (1).txt>) | Extension | Transpiles and runs TypeScript inside Xcode. Needs Xcode and internet. |

## Repository layout

```
Rivet-v3.20/
├─ Rivet.Loader        the package manager itself
├─ SonaVelle.Loader    console executor app
├─ xcode (1).txt       Xcode app package
├─ lua (1).txt         Lua language extension
├─ python (1).txt      Python language extension
├─ typescript (1).txt  TypeScript language extension
└─ rivet-banner.png    README banner
```

## How packages hook in

Every package carries a small manifest at the top of the file, which is how Rivet knows what it is and what it needs:

```js
/* @rivet {"id": "lua", "name": "Lua", "ver": "1.0.0", "kind": "ext",
           "desc": "Run Lua in Xcode (Fengari). Needs internet.",
           "needs": ["xcode"]} */
```

The extension then registers itself and adds a runner to the host app, so Xcode picks up a new language the moment the extension is installed.

---

<p align="center">
  <sub>Built by <b>RelayPoint™</b> · package manager for browser console apps</sub>
</p>
