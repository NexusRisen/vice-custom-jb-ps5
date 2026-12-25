<p align="center">
  <img src="assets/vice-screens/banner.png" alt="Vice Custom JB: Direct-LAN GTA VI Story Save Editor for Jailbroken PS5" width="100%">
</p>

<h1 align="center">Vice Custom JB</h1>
<h3 align="center">Edit Jailbroken PS5 GTA VI Story Saves Directly Over Wi-Fi / LAN</h3>
<p align="center"><strong>No PS5 Data Transfer · No Cloud Queues · No Manual FTP · No <code>elfldr</code> Required</strong></p>

<p align="center">
  <a href="https://github.com/NexusRisen/vice-custom-jb-ps5/releases/latest"><img alt="Download Latest Release" src="https://img.shields.io/badge/⬇_DOWNLOAD_LATEST_RELEASE-Windows_%2B_Android_%2B_ELF-ff2a85?style=for-the-badge&labelColor=0f1422"></a>
  <a href="https://vicecustom.net/jb"><img alt="Vice Custom JB Guide" src="https://img.shields.io/badge/🌐_VICE_CUSTOM_JB_GUIDE-vicecustom.net%2Fjb-26e6d8?style=for-the-badge&labelColor=0f1422"></a>
  <a href="https://discord.gg/vicecustom"><img alt="Discord Support" src="https://img.shields.io/badge/Discord-discord.gg%2Fvicecustom-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=0f1422"></a>
</p>

<p align="center">
  <a href="https://github.com/NexusRisen/Vice-Custom/releases/latest"><img alt="Main Vice Custom App" src="https://img.shields.io/badge/Main_App-Vice_Custom-ff2a85?style=flat-square&labelColor=0f1422"></a>
  <a href="https://vicecustom.net/host"><img alt="Host a PS5 Worker" src="https://img.shields.io/badge/Host_PS5_Worker-vicecustom.net%2Fhost-26e6d8?style=flat-square&labelColor=0f1422"></a>
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-7d2569?style=flat-square&labelColor=0f1422"></a>
  <img alt="100% Local LAN" src="https://img.shields.io/badge/Network-100%25_Local_LAN-35c26d?style=flat-square&labelColor=0f1422">
  <img alt="PS5 Firmware" src="https://img.shields.io/badge/PS5_FW-%E2%89%A413.60_%2B_14.00%E2%80%9314.42-ff943c?style=flat-square&labelColor=0f1422">
</p>

<p align="center">
  <a href="#3-step-setup"><b>Setup</b></a> &nbsp;·&nbsp;
  <a href="#why-vice-custom-jb"><b>Why Vice Custom JB</b></a> &nbsp;·&nbsp;
  <a href="#screenshots"><b>Screenshots</b></a> &nbsp;·&nbsp;
  <a href="#already-hosting-for-vice-custom"><b>For PS5 Hosts</b></a> &nbsp;·&nbsp;
  <a href="#pc-port-exports"><b>PC Ports</b></a> &nbsp;·&nbsp;
  <a href="#safety"><b>Safety</b></a> &nbsp;·&nbsp;
  <a href="#build-from-source"><b>Build</b></a> &nbsp;·&nbsp;
  <a href="#licence--attribution"><b>Credits</b></a>
</p>

> [!IMPORTANT]
> **Vice Custom JB** is an independent modified version maintained by **NexusRisen** ([vicecustom.net/jb](https://vicecustom.net/jb) · [NexusRisen/Vice-Custom](https://github.com/NexusRisen/Vice-Custom)). It is **not** the official Save Garage release and is not made, checked, or supported by NotHGM.
>
> **Full credit to [chewlord76/save-garage-jb-ps5](https://github.com/chewlord76/save-garage-jb-ps5)** for building the direct-LAN jailbroken PS5 bridge and companion payload (`vicecustom-jb-ps5.elf`), **earthonion** for the `garlic-savemgr` CMP modules, and **Billyym1** for the Android APK port ([Billyym1/savegarage-apk.](https://github.com/Billyym1/savegarage-apk.)).
>
> Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage) · [Support Save Garage](https://savegarage.dev/support)

---

## 3-Step Setup

### 1. Start Payload Manager (or `elfldr`) on Your PS5
- **Auto-starts the ELF for you:** Just start **Payload Manager** (`:8084`) or **`elfldr`** (`:9021`) on your jailbroken PS5 — when you click **`Connect & Scan Saves`**, the app **automatically uploads and starts `vicecustom-jb-ps5.elf`** if port `:9024` isn't running yet. *(You can also launch `vicecustom-jb-ps5.elf` manually if you prefer.)*
- **One universal ELF** supports **FW `≤ 13.60` and `14.00–14.42`** *(built with official `ps5-payload-dev/sdk` `dfcd88c5` + `clang-18`; `13.60` & earlier paths unchanged; works with [ElNino](https://github.com/BreadJS/elnino) on `14.00–14.42` with no `kstuff` or ShadowMount needed; `14.23–14.42` is community-tested)*.

### 2. Connect & Open a Save
- **Desktop (Windows / macOS / Linux):** Use **Vice Custom** ([vicecustom.net/jb](https://vicecustom.net/jb)) and click **PS5 JB** in the top bar, or run this standalone JB build directly.
- **Android:** Install the Android APK *(ported from [Billyym1/savegarage-apk.](https://github.com/Billyym1/savegarage-apk.) — full credit to Billyym1!)*.
- Enter your **PS5 IP** *(PS5 → Settings → Network → Connection Status)* and click **`Connect & Scan Saves`**.
- Click **`Load mission names`** *(download/load your GTA VI `keys.json` once if prompted)*, then click any slot. Your original save is **backed up automatically** before opening.

### 3. Edit & Send Back (or Export for PC)
- Edit money, cars, outfits, weapons, stats, cheats, missions, or teleport location.
- **Close GTA VI on your PS5** first so the game doesn't overwrite your slot from RAM.
- Pick your **Target PS5 slot**, tick the confirmation box, and click **`Send Save to PS5`** — or export directly for PC ports.

*Tip: Want a new slot instead of overwriting an existing one? Save into an empty slot in GTA VI, close the game, click **`Refresh slots & mission names`**, and pick the new slot.*

---

## Why Vice Custom JB?

- **Direct LAN (`:9024`):** Your saves and `keys.json` never leave your home network.
- **No `elfldr` Required:** Runs straight from **Payload Manager** *(with optional `:9021` LAN deploy)*.
- **Native On-Console PFS Engine:** Mounts temporary copies only, rebuilds containers cleanly, and verifies by remounting before swapping.
- **Mission-Labeled Slots:** Shows `Manual save 1 (SARC0000) — Company Cars · <date>` instead of cryptic folder IDs.
- **Cross-Slot Safe & Retail Ready:** Handles pushing to another slot safely and supports retail `PPSA38500` saves.
- **Built Into Vice Custom:** Also available directly inside the main [Vice Custom](https://github.com/NexusRisen/Vice-Custom) desktop app alongside PS5 Data Transfer and Xbox Series Cloud modes.

---

## Already Hosting for Vice Custom?

If you have a jailbroken PS5 and are helping host a **ViceSave** worker (`vicesave-ps5.elf`) for retail PS5 players at **[vicecustom.net/host](https://vicecustom.net/host)**:
- Use **Vice Custom JB** (`:9024`) to edit your own personal GTA VI saves instantly over LAN with zero queues and zero Data Transfer steps.
- Run **`vicesave-ps5.elf`** in the background whenever you want to help non-jailbroken PS5 players decrypt and re-sign saves faster.

---

## What You Can Edit

Story mode only. Every edit is clearly labeled **Tested on PS5**, **Experimental**, or **Can break your save**.

| Category | Highlights |
|---|---|
| **Money** | Bank (up to `$2,000,000` spendable tier), Family Savings, and cash (`$20,000`) for Lucia & Jason, plus optional BuckMe pending deposits & stacks. |
| **3D Garage & Car Studio** | Add up to **40 vehicles** (163 cars/bikes, 328 with Experimental), custom license plates, trunks & loot bags, tracker removal, paint finishes, and full-screen 3D **Car Editor Studio** with parts merging, presets, and Undo/Redo. |
| **Police, Standout & Special** | **Police/emergency/slicktop looks**, **55 standout builds**, **edition cars**, plus military/service vehicles like the **Rhino Tank**, **Brigade**, **'20 Marshall**, and **'92 Patriot**. |
| **3D Wardrobe & Outfits** | Full **3D Wardrobe**, **Unlock all clothing for both**, **buildable NPC clothes/chains**, hats/neckwear/watches/jewellery, body sliders, eye colours, tattoos, outfit editor, and share codes. |
| **Character Looks (Experimental)** | Swap NPC looks onto Lucia or Jason with one-click restore to their original look. |
| **Guns, Ammo & Consumables** | Refill every carried ammo type, add guns & weapon kits, preview **55 guns in 3D** with attachments, unlock finishes, and edit consumables (Adrenaline, Zombix, Cigarettes, Cigars, Vapes, Manifesticks). |
| **Completion & Cheats** | Complete the full **100% checklist** (stunts, collectibles, gyms, robberies, hoops, shooting ranges, races, Bret's Target Decks, compendium), unlock all **62 story cheats**, re-offer missed events, and fix softlocks. |
| **Stats, World & Map** | 90 named stats, trophy counters, health/armour/vest, strength/cardio/focus levels & capacity bars, time of day, relationship, full **889-region map reveal**, and **2D/3D Teleport map** of Leonida. |

---

## Screenshots

<p align="center">
  <img src="assets/vice-screens/garage-studio.png" alt="Vice Custom 3D Garage and Car Editor Studio" width="94%">
  <br><b>3D Garage &amp; Car Editor Studio:</b> Spin your actual garage cars in 3D, edit paint, wheels, stance, body kits, custom Leonida plates, Fuel, Condition, and Radio.
</p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/vice-screens/studio-editor.png" alt="Vice Custom Main Save Studio" width="100%"><br><b>Main Save Studio:</b> Top-bar console switcher, Recent Saves, Streamer Mode, and 1-click Quick Boosts.</td>
    <td width="50%" valign="top"><img src="assets/vice-screens/garage-fleet.png" alt="Vice Custom Car Quick Actions and Radio Stations" width="100%"><br><b>Car Quick Actions &amp; 25 Radio Stations:</b> One-click Repair, Full fuel, Clean cars, Bigger trunk, and 25 radio stations.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/vice-screens/trunk-editor.png" alt="Vice Custom Car Trunk Editor" width="100%"><br><b>Car Trunk Editor:</b> Resize trunks up to 10 slots and pack Narcotics &amp; Jewelry stash bags.</td>
    <td width="50%" valign="top"><img src="assets/vice-screens/guns-consumables.png" alt="Vice Custom Pocket Consumables Editor" width="100%"><br><b>Pocket Consumables:</b> Set exact counts or max Zombix, Adrenaline, Cigarettes, Cigars, Vapes, and more.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/vice-screens/editor-money.png" alt="Vice Custom Money and BuckMe Accounts Editor" width="100%"><br><b>Money &amp; BuckMe Accounts:</b> Live Net Worth breakdown, safe bank limits, and pending deposits.</td>
    <td width="50%" valign="top"><img src="assets/vice-screens/teleport-map.png" alt="Vice Custom Interactive Leonida Teleport Map" width="100%"><br><b>Interactive Leonida Teleport Map:</b> Click any landmark or street-level spot to teleport.</td>
  </tr>
</table>

### In-Game PS5 Results

<table>
  <tr>
    <td width="33%" valign="top"><img src="docs/media/100pct-completion.jpg" alt="100% completion on PS5" width="100%"><br><b>100.0% completion</b> on PS5</td>
    <td width="33%" valign="top"><img src="docs/media/money-2million.jpg" alt="$2M bank balance on PS5" width="100%"><br><b>$2,000,000</b> in the bank</td>
    <td width="33%" valign="top"><img src="docs/media/rhino-tank-ocean-drive.jpg" alt="Rhino Tank on Ocean Drive" width="100%"><br><b>Rhino Tank</b> on Ocean Drive</td>
  </tr>
</table>

---

## PC Port Exports

Step 3 lets you export your edited PS5 save straight to PC builds:

| Button | Output | Best For |
|---|---|---|
| **Download for PC Ports (.zip)** | `ASAV v2` slot folder (`7952987A/saves/...`) | **VODKA**, **Whiplash**, and other Xbox-build GTA VI PC ports |
| **Download VIctory Import (.zip)** | Standalone import archive | **VIctory** (`F1 → IMPORT SAVE`) |
| **Download Raw Save** | Decrypted inner `JSAV` file | Backups & inspection (no `keys.json` needed) |

*Note: PC exports convert the save from PS5 (`ASAV v1`) to Xbox-build (`ASAV v2`) format once `keys.json` is loaded.*

---

## Safety

- **Read-only scanning & pulling:** Listing slots, peeking mission names, and opening saves **never touch** `/user/home/.../savedata_prospero/`. Mounting uses temporary copies under `/data/vicecustom-jb/tmp` only.
- **Automatic PC backups:** Every opened save writes an immutable timestamped ZIP (raw `sdimg_*` + decrypted bundle + SHA-256) on your PC first.
- **Guarded writes & PS5 backup:** Pushing requires explicit confirmation (`confirm_overwrite=1`), backs up the target slot to `/data/vicecustom-jb/backups/` on the PS5, rebuilds the PFS container, **remount-verifies** it (including the 96-byte `keystone`), and swaps atomically via `rename()`.

<details>
<summary><b>Architecture & PS5 Payload HTTP API (port 9024)</b></summary>

```mermaid
flowchart LR
    PC["PC: Vice Custom JB\n(:7283)"] <-->|"LAN HTTP :9024"| ELF["PS5: vicecustom-jb-ps5.elf\n(Payload Manager / opt. elfldr :9021)"]
    ELF -.->|"Read-only scan/copy"| SAVE["/user/home/<uid>/savedata_prospero/"]
    ELF -->|"Temp mount only"| TMP["/data/vicecustom-jb/tmp"]
    PC -->|"Immutable ZIP"| PCBAK["PC Backups"]
    ELF -->|"Pre-overwrite backup"| PS5BAK["/data/vicecustom-jb/backups/"]
    ELF -->|"Rebuild + remount verify + rename()"| SAVE
```

| Endpoint | Purpose | Writes PS5? |
|---|---|---|
| `GET /api/jb/health` | Service check & `pprCreate` status | Never |
| `GET /api/jb/saves` | List console save slots | Never |
| `GET /api/jb/raw?path=...` | Stream raw `sdimg_*` bytes for backup | Never |
| `POST /api/jb/pull?path=...` | Mount temp copy & return bundle ZIP | Never |
| `POST /api/jb/push?path=...&confirm_overwrite=1` | Backup, rebuild, verify & swap slot | Guarded |

</details>

---

## Build from Source

```bash
# Run PC app from source
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python engine/main.py --open

# Package standalone builds (requires PyInstaller)
scripts\build_windows.bat          # Windows → build_out/dist/SaveGarage/SaveGarage.exe
./scripts/build_linux.sh           # Linux

# Build PS5 payload (build ps5-payload-dev/sdk >= dfcd88c5 with clang-18 / lld-18)
git clone https://github.com/ps5-payload-dev/sdk.git /tmp/ps5-sdk-src
git -C /tmp/ps5-sdk-src checkout --detach dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0
make -C /tmp/ps5-sdk-src LLVM_CONFIG=llvm-config-18 DESTDIR=/tmp/ps5-payload-sdk install
cd ps5-payload && make PS5_PAYLOAD_SDK=/tmp/ps5-payload-sdk && python3 patch_fw_1423.py vicecustom-jb-ps5.elf && cp vicecustom-jb-ps5.elf ../assets/ps5/

# Build Android APK (credit: Billyym1/savegarage-apk.; requires JDK 17, Android SDK 34, Gradle 8.7)
python android/prepare_assets.py && cd android && gradle --no-daemon assembleDebug

# Quick tests & static check
python -m unittest tests.test_jb_ps5 -v
```

---

## Licence & Attribution

Licensed under **GNU GPL v3.0** — see [LICENSE](LICENSE), [NOTICE](NOTICE), and [CREDITS.md](CREDITS.md). Game artwork and data are `(c) Rockstar Games / Take-Two Interactive` (fan-made tool, not endorsed).

- **Direct-LAN Jailbroken PS5 bridge & companion payload (`vicecustom-jb-ps5.elf`):** Built by **[chewlord76](https://github.com/chewlord76/save-garage-jb-ps5)**, using `garlic-savemgr` CMP modules by **earthonion**.
- **Android APK port:** Built by **[Billyym1](https://github.com/Billyym1/savegarage-apk.)**.
- **Vice Custom JB integration & website:** Maintained by **[NexusRisen](https://github.com/NexusRisen/Vice-Custom)** ([vicecustom.net/jb](https://vicecustom.net/jb)).
- Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage). This is an unofficial modified version built for direct-LAN jailbroken PS5 consoles and is not made, checked, or supported by NotHGM.
