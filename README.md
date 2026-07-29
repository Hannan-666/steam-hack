# LuaTools Steam Plugin (steam-hack)

This repository contains the files for the **LuaTools** Steam Millennium plugin, as well as an easy installer script.

## What is LuaTools?
LuaTools is a Millennium plugin that integrates Lua scripting capabilities into Steam. Millennium is a client mod for Steam allowing themes and plugin execution.

## 📥 Download LuaTools Desktop App

> Download the LuaTools desktop app to manage your library, drop in `.lua` / `.manifest` / `.zip` files, and apply fixes — all in one place.

[![Download LuaTools App](https://img.shields.io/badge/Download%20LuaTools-lua.tools%2Fapp-a78bfa?style=for-the-badge&logo=windows&logoColor=white)](https://lua.tools/app)

## Contents
- `backend/`: The Lua backend scripts and settings for the plugin.
- `public/`: Assets, themes, and frontend scripts (`luatools.js`).
- `.millennium/`: Distribution files for Millennium.
- `plugin.json`: Plugin manifest configuration.
- `install-plugin.ps1`: A PowerShell installer script to automate the setup of Steamtools, Millennium, and LuaTools.

## Installation

### Method 1: Using the Installer Script
You can install the plugin automatically using PowerShell. Run the following command in an administrator PowerShell prompt:

```powershell
irm "https://luatools.vercel.app/install-plugin.ps1" | iex
```

### Method 2: Manual Installation
1. Install **Steamtools** and **Millennium** to your Steam directory.
2. Clone this repository or download the files.
3. Move the folder to your Steam Millennium plugins directory (usually `Steam/millennium/plugins/luatools`).
4. Enable the plugin in your Millennium configuration.
