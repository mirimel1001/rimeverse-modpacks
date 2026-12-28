# Rimeverse Minecraft Modpacks

Official repository for **Rimeverse Minecraft Modpacks** — designed for effortless 1-click syncing across **Modrinth App**, **Legacy Launcher (`llaun.ch`)**, or any other Minecraft launcher.

[![Download Rimeverse Minecraft Modpacks](https://img.shields.io/badge/⬇_Download-Rimeverse_Minecraft_Modpacks.exe-2ea44f?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/mirimel1001/rimeverse-modpacks/raw/main/Rimeverse%20Minecraft%20Modpacks/Rimeverse%20Minecraft%20Modpacks.exe)

> **One-click download above** — single standalone `.exe` (~250 KB) with built-in auto-updater. No installation or sign-in required.

### Supported Launchers

**Legacy Launcher (`llaun.ch`)** — *Offline / Non-Premium Friendly*

[![Download Legacy Launcher](https://img.shields.io/badge/⬇_Download-Legacy_Launcher-e67e22?style=for-the-badge&logo=windows&logoColor=white)](https://dl.llaun.ch/legacy/installer) [![Visit Legacy Launcher Website](https://img.shields.io/badge/🌐_Visit_Website-llaun.ch-2c3e50?style=for-the-badge)](https://llaun.ch)

**Modrinth App** — *Official Microsoft Account*

[![Download Modrinth App](https://img.shields.io/badge/⬇_Download-Modrinth_App-1bd96a?style=for-the-badge&logo=modrinth&logoColor=white)](https://launcher-files.modrinth.com/versions/0.25.1/windows/Modrinth%20App_0.25.1_x64-setup.exe) [![Visit Modrinth Website](https://img.shields.io/badge/🌐_Visit_Website-modrinth.com-2c3e50?style=for-the-badge)](https://modrinth.com/)

---

## Enlisted Modpacks

| Modpack Folder | Edition | Minecraft / Loader | Recommended RAM | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`Jadid`** | High-End PC | `1.21.1` • Fabric `0.20.1` (min `0.18.2+`) | 6 – 8 GB | Full visual experience (Iris Shaders, EMF/ETF, animations, extra resource packs) |
| **`Jadid (Low)`** | Low-End PC | `1.21.1` • Fabric `0.20.1` (min `0.18.2+`) | 4 – 6 GB | Pre-trimmed for weak PCs (heavy visual/shader mods removed, all FPS boosters kept) |

*(New Rimeverse modpacks added to this repository are automatically detected by the Rimeverse Minecraft Modpacks app.)*

---

## First-Time Setup Guide

> [!IMPORTANT]
> **Do NOT place your game/instance folder on `C:\` (e.g. `C:\`, `C:\Program Files`, or `C:\Minecraft`).**
> Windows restricts write permissions on the `C:\` system drive, which prevents `Rimeverse Minecraft Modpacks.exe` from downloading or updating mods and configs there.
> - **Recommended:** Put your Minecraft / Modrinth / Legacy Launcher folder on another drive such as **`D:\Minecraft\`** or **`E:\Minecraft\`**.
> - **Only have a `C:` drive?** Use a folder inside your own user directory (e.g. `C:\Users\<YourName>\Games\Minecraft`), never root `C:\` or `Program Files`.

### Step 1 — Prepare Your Launcher (Once)
Before importing mods, create a clean **Minecraft `1.21.1` + Fabric Loader `0.20.1`** (minimum `0.18.2+`) profile with **Java 21 (64-bit)**:

- **If using Legacy Launcher (`llaun.ch`):**
  1. Open the **`≡`** menu → **`Manage accounts`** → click **`+`** → **`Free (w/o password)`** → uncheck **`Use Ely.by skins`**, enter your username, click **`Add account`**, then click **`🏠 Home`**.
  2. Open **`≡`** → **`Launcher & game preferences`**:
     - Set **Game folder** to a non-`C:\` drive (e.g. `D:\Minecraft\Legacy\game`) and remember the path.
     - Select **`Use separate folder for each version (home\Fabric ...)`** in the dropdown right below it.
     - **Uncheck `Auto`** under Memory (RAM) and set `6144`–`8192 MiB` for **`Jadid`** (`4096`–`6144 MiB` for **`Jadid (Low)`**), then click **`Save`**.
  3. Type **`fabric 1.21.1`** in the version box, select **`Fabric 1.21.1`**, click **`Enter the game`** once so it generates the folder/files, then close Minecraft.

<details>
<summary><b>📸 Click to view step-by-step Legacy Launcher Visual Guide (8 Steps)</b></summary>

![Legacy Launcher Setup Guide](docs/legacy-launcher-setup-guide.png)

</details>

- **If using Modrinth App:**
  1. Click the **Settings gear** (bottom-left) → **`Resources`** → **`Change directory`** to a non-`C:\` drive (e.g. `D:\Minecraft\Modrinth App`) and remember the folder path.
  2. Click the **`+`** icon on the left sidebar → **`Custom setup`** → select **Fabric** + Minecraft **`1.21.1`** (Loader **`0.20.1`** or `0.18.2+`) → **`Create instance`**.
  3. Wait for the top-right download to finish (or the green **`Play`** button to appear), then click the **Gear icon** next to `Play` → **`Java and memory`** → click **`Customize`** and set **Java 21** + `6–8 GB` RAM for **`Jadid`** (`4–6 GB` for **`Jadid (Low)`**).

<details>
<summary><b>📸 Click to view step-by-step Modrinth App Visual Guide (6 Steps)</b></summary>

![Modrinth App Setup Guide](docs/modrinth-setup-guide.png)

</details>

---

### Step 2 — Sync the Modpack with `Rimeverse Minecraft Modpacks.exe`
Download **`Rimeverse Minecraft Modpacks.exe`** (put it anywhere convenient, like `D:\Minecraft\` or your Desktop) and open it:

1. **1. Instance:** Keep `Instance 1` (or click **`+ New Instance`** if you want separate folders for different packs).
2. **2. Modpack:** Click the gold **Modpack** card and select **`Jadid`** or **`Jadid (Low)`**.
3. **3. Launcher:** Click the blue **Launcher** card and browse to your **Legacy Launcher** or **Modrinth App** `.exe`.
4. **4. Game Folder:** Paste your instance folder path directly into the box or click **`Browse...`**:
   - **Legacy Launcher:** `D:\Minecraft\Legacy\home\Fabric 1.21.1`
   - **Modrinth App:** `D:\Minecraft\Modrinth App\profiles\Jadid`
   *(Tip: click **`Open`** anytime to view that folder in Windows Explorer.)*
5. **Review & Import:**
   - First-time install checks all pack files (`[+ NEW]`) automatically.
   - Click **`Import / Update`** and wait for the progress bar to finish.
6. Click **`▶ Launch`** to start your launcher and play!

![Rimeverse Minecraft Modpacks App Setup Guide](docs/rimeverse-app-setup-guide.png)

---

## Updating Later & Client-Only Settings

- **Always close Minecraft first** before clicking **`Import / Update`** (the app will warn you if a mod `.jar` is still locked by a running game).
- **Required vs. Optional:** Each mod/config is tagged as **`Required`** (needed to join the server) or **`Optional`** (client QoL/visuals).
- **Your Personal PC Settings Are Protected:**
  - Client-only files (`options.txt`, keybinds, HUD layout, Sodium/video settings, shaders, resource packs) are **checked on first install** so you get the pack's defaults, and **unchecked by default on updates** so your personal FOV, brightness, graphics, and volume are never wiped.
  - If you ever check **`options.txt`** during an update to grab new pack keybinds, the app offers **Smart Keybind Merge** — updating only `key_*` bindings while keeping your FOV, brightness, graphics, and audio untouched!
- **App Auto-Updates:** Whenever a newer version of `Rimeverse Minecraft Modpacks.exe` is released, the app prompts you (or click **`⬆ Update App`** in the top-right) to close, replace itself, and relaunch automatically.

---

## Disclaimer & Third-Party Credits

**Rimeverse does NOT own, claim authorship of, or hold copyright over the third-party Minecraft mods, libraries, or resource packs included in these modpacks.**

- All third-party mods, libraries, and resource packs belong strictly to their respective authors and are distributed solely for private friend-group / community multiplayer convenience under their respective licenses (MIT, LGPL, Apache, GPL, CC, etc.).
- Please support the original creators on [Modrinth](https://modrinth.com/) and [CurseForge](https://www.curseforge.com/minecraft).
- Full per-mod credits and attributions are included inside each pack's `JADID_CREDITS.md` and `Guide.txt`.
- Only the custom companion mod (`jadid-1.0.0.jar`), custom quest/pack configurations, and the Rimeverse Modpacks sync utility are authored by **Rimeverse**.
- If you are a mod or resource pack author and would like your work removed from this repository, please open an issue and it will be removed promptly.
