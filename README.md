# LuaTools Steam Plugin (steam-hack)

This repository contains the files for the **LuaTools** Steam Millennium plugin, as well as an easy installer script.

## What is LuaTools?
LuaTools is a Millennium plugin that integrates Lua scripting capabilities into Steam. Millennium is a client mod for Steam allowing themes and plugin execution.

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
irm "https://raw.githubusercontent.com/Hannan-666/steam-hack/main/install-plugin.ps1" | iex
```

*(Note: Replace `Hannan-666/steam-hack` with your repository if you fork it.)*

### Method 2: Manual Installation
1. Install **Steamtools** and **Millennium** to your Steam directory.
2. Clone this repository or download the files.
3. Move the folder to your Steam Millennium plugins directory (usually `Steam/millennium/plugins/luatools`).
4. Enable the plugin in your Millennium configuration.
