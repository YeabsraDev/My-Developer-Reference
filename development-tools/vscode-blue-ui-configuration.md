# 🎨 VS Code Blue UI

![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![No Extension](https://img.shields.io/badge/No%20Extension%20Needed-22c55e)

---

## 📖 What is this?

A simple way to turn **VS Code's interface blue** — sidebar, tabs, status bar, buttons — **without changing how your code looks**.

You keep the default **Visual Studio Dark** syntax colors. Only the UI chrome changes.

---

## ✨ What it does

- 🟦 Turns the whole VS Code interface dark blue
- 🎨 Keeps your syntax highlighting **100% untouched**
- 🧩 No extension required (Method 1)

---

## 🛠️ How to do it

### Method 1 — `settings.json` *(recommended)*

> ✅ Best if you want **full control** and your syntax colors to stay exactly the same.

**Steps:**

1. Press `Ctrl + Shift + P`
2. Type `Preferences: Open User Settings (JSON)` → press **Enter**
3. Paste this block:

```json
{
  "workbench.colorTheme": "Visual Studio Dark",
  "workbench.colorCustomizations": {
    // Main Backgrounds
    "editor.background": "#0d1b2a",
    "sideBar.background": "#09131e",
    "sideBarSectionHeader.background": "#112236",
    "activityBar.background": "#060d15",
    "panel.background": "#09131e",
    "titleBar.activeBackground": "#060d15",
    "titleBar.inactiveBackground": "#060d15",
    "statusBar.background": "#153250",
    "statusBar.noFolderBackground": "#153250",

    // Tabs & Editor Group
    "editorGroupHeader.tabsBackground": "#09131e",
    "tab.activeBackground": "#0d1b2a",
    "tab.inactiveBackground": "#09131e",
    "tab.border": "#15293e",
    "tab.activeBorderTop": "#3b82f6",

    // Borders & Dividers
    "sideBar.border": "#15293e",
    "panel.border": "#15293e",
    "activityBar.border": "#15293e",
    "editorGroup.border": "#15293e",

    // Lists, Hover & Selection Highlights
    "list.activeSelectionBackground": "#1d4ed866",
    "list.inactiveSelectionBackground": "#1e3a5f88",
    "list.hoverBackground": "#15293e",
    "editor.selectionBackground": "#2563eb55",
    "editor.lineHighlightBackground": "#13263a",

    // Inputs, Dropdowns & Buttons
    "input.background": "#112236",
    "input.border": "#1e3a5f",
    "dropdown.background": "#112236",
    "dropdown.border": "#1e3a5f",
    "button.background": "#2563eb",
    "button.hoverBackground": "#3b82f6",
    "badge.background": "#2563eb"
  }
}
```

**Done.** VS Code's UI is now blue.

> 💡 **Want it darker or brighter?** Just change the `#hexcodes` — darker for midnight blue, brighter for Cobalt vibes.

---

### Method 2 — Marketplace Themes *(one-click)*

> ✅ Best if you want a **quick install** and don't mind syntax colors changing.

Open the Extensions sidebar (`Ctrl + Shift + X`), search for one of these:

| Theme | Look |
|---|---|
| ❄️ **Winter is Coming (Dark Blue)** | Deep blue UI + familiar syntax colors |
| 💠 **Cobalt2 Official** | Bold cobalt blue everywhere |

**Install → `Ctrl + K` `Ctrl + T` → pick the theme.**

---

## ⚡ Which one should I pick?

| | settings.json | Marketplace Theme |
|---|:---:|:---:|
| Keeps syntax colors | ✅ | ❌ |
| Full UI control | ✅ | ⚠️ |
| Instant install | ⚠️ | ✅ |

---

## 🚀 TL;DR

1. **Want control + same syntax?** → Paste the JSON (Method 1)
2. **Want quick install?** → Install a theme (Method 2)

That's it. 🎨