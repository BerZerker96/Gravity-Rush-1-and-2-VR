
<img width="2064" height="1152" alt="1798537913559" src="https://github.com/user-attachments/assets/a23762f5-1014-4afa-ab18-c8e72a748d67" />


# 🌌 GRVR — Gravity Rush 1 and 2 VR

**Play Gravity Rush Remastered and Gravity Rush 2 in VR.** One file per game. Works with any OpenXR headset.


<img width="6644" height="2668" alt="grrr" src="https://github.com/user-attachments/assets/9fac8b27-08ac-4648-a3ad-fe2e66e3c9a4" />



---

## 📦 Install

| Step | What to do |
|:---:|---|
| **1️⃣** | Install the PC port of your game: **[GRRport](https://github.com/junminlee2004/GRRport)** for Gravity Rush Remastered, **[GR2port](https://github.com/junminlee2004/GR2port)** for Gravity Rush 2. Check that it starts. |
| **2️⃣** | Open this download's folder for that game and copy **`version.dll`** next to the port's `.exe`. |
| **3️⃣** | Start your headset, then start the game. |

> 🎮 In the game, **hold L3 + R3** (or press **F2**) for the VR panel.

| | |
|---|---|
| ❌ **Uninstall** | Delete `version.dll` |
| 🖥️ **Play flat** | Set `vr = false` in `vr\vr_config.txt` |
| 🔄 **Port updates** | Update whenever you like and leave the DLL where it is. New things from the port reach VR with the next GRVR release |
| ⚠️ **"MSVCP140.dll is missing"** | Install the [Visual C++ runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe) |
| 🔁 **Another mod uses `version.dll`** | Rename ours to `dxgi.dll` |

---

## ✨ Features

| | Feature | |
|:---:|---|---|
| 👓 | **Native stereo** | Both eyes in every frame, at your headset's full rate |
| 🥽 | **Any headset** | Canted, tall, wide or narrow. Menus always fit your view |
| 🎯 | **Head aim** | Your head aims the crosshair and Kat, never the world |
| 🧍 | **First person** | Locked to Kat's head, with a stabilizer against head bob |
| 🧾 | **HUD** | Follows your aim, locks to your head, or stays in place |
| 💬 | **Conversations** | Pictures and bubbles hang in the 3D world, with their own size and distance |
| 🎬 | **Big screens** | Separate sizes for menus, dialogue and films |
| ⏩ | **Game speed** | 0.1x to 4x, without changing voices or music |
| 🚀 | **Upscaling** | DLSS, FSR 3.1, FSR 4, XeSS and SGSR 2, each eye on its own |
| 🎨 | **Picture** | Resolution, sharpening, contrast, saturation, brightness, FXAA |
| ✒️ | **Outlines** | Width and strength of the cel shading lines |
| 🧪 | **Cheats** | All the ports' cheats, most of them switch at once |
| 📷 | **Screenshots** | What your left eye sees, HUD included, in full size |

---

## 🎮 Controls

| Key | Pad | Does |
|:---:|:---:|---|
| **F2** | **hold L3 + R3** | VR panel |
| **End** | | First / third person |
| **Delete** | | Screenshot |
| **F3** | | Recentre |
| **F4** | | Head aim on / off |
| **F6 / F7 / F5** | | Slower / faster / normal speed |

Change any of them on the panel's **Keys** page.

---

## 📁 Your files

All of it is next to the game's `.exe`:

| | |
|---|---|
| ⚙️ `vr\vr_config.txt` | Settings |
| 📷 `screenshots` | Screenshots |
| 📝 `vr\logs` | Logs |

---

## 💡 Too slow?

1. **Picture** page: set *Resolution preset* to **Quality** or **Balanced**.
2. Then set *Drawn view* to **0.85** and leave *Edge fill* on.
3. Or turn on an upscaler, below.

---

## 🚀 DLSS and other upscalers

On the panel's **Graphics** page, pick an *Upscaler*, restart the game, then set *Upscaler quality* whenever you like. The top of the panel shows both sizes while one runs.

| Upscaler | Graphics card | Extra file |
|---|---|---|
| **DLSS** | NVIDIA RTX | [`nvngx_dlss.dll`](https://github.com/NVIDIA/DLSS/tree/main/lib/Windows_x86_64/rel) in `userdata\dlss` |
| **XeSS** | Any recent one | [`libxess.dll`](https://github.com/intel/xess/releases) in `userdata\xess` |
| **FSR 4** | One that supports it | The port's FSR 4 files in `userdata\fsr4_lite` |
| **FSR 3.1, SGSR 2, FSR 1** | Any | None |

`userdata` is the port's own folder. With the upscaler off, **FXAA** smooths the edges (on at 0.35).

---

## 🐞 Report an issue

Open an issue on the mod's page at [github.com/BerZerker96](https://github.com/BerZerker96) with:

| | |
|:---:|---|
| 📝 | `vr\logs\log.txt` |
| 🥽 | Your headset and graphics card |
| 🎮 | Which game, and what you were doing |
| 📷 | A screenshot, if it is something you can see |

> 🚧 This is an **alpha**. Reports help a lot.

---

## 🙏 Credits

| Who | For |
|---|---|
| **mark-mon** | The VR framework is built on: XrBridge OpenXR host, vrkit VR panel, proxy loader, Stereo Rebuild |
| **[junminlee2004](https://github.com/junminlee2004)** | The native PC ports, [GRRport](https://github.com/junminlee2004/GRRport) and [GR2port](https://github.com/junminlee2004/GR2port). This mod would not exist without them |
| **[shadPS4](https://github.com/shadps4-emu/shadPS4)** | The PS4 emulator the ports are based on |
| **[Khronos](https://github.com/KhronosGroup/OpenXR-SDK)** | OpenXR |
| **[Dear ImGui](https://github.com/ocornut/imgui)** | The panel's drawing |
| **SIE Japan Studio** | Gravity Rush |

---

📄 GPL-2.0-or-later, like the ports. Source code is in `source`. No game files are included; you need your own copy.
