<div align="center">

# LumiROM Ecosystem

<img src="https://raw.githubusercontent.com/LumiROM/LumiROM/main/LumiROM/logo/LumiROM.png" alt="LumiROM Logo"/>

### One UI for Samsung MediaTek devices

![License](https://img.shields.io/badge/License-MIT-00ff88?style=for-the-badge)
![GitHub followers](https://img.shields.io/github/followers/Luminous418?style=for-the-badge&logo=github&label=Followers)
![GitHub stars](https://img.shields.io/github/stars/LumiROM/LumiROM?style=for-the-badge&logo=github)

<br>

**LumiROM** takes official Samsung firmware and reconstructs it from scratch — applying heavy optimizations,
Knox patches, EROFS compression and a performance-first profile — to give low-end MediaTek devices a completely new life.

> **Why no Galaxy AI?** These phones (4–6 GB RAM, no NPU) cannot run the full AI stack without lag, memory pressure and battery drain, so official LumiROM builds are AI-free. AI is disabled by default; add `--ai` if you want to compile it in.

</div>

---

## Screenshots

<p align="center">
  <img src="https://raw.githubusercontent.com/LumiROM/LumiROM/main/changelogs/screenshots/homescreen.jpg" width="30%" alt="One UI 9 home screen"/>
  <img src="https://raw.githubusercontent.com/LumiROM/LumiROM/main/changelogs/screenshots/lockscreen.jpg" width="30%" alt="Lock screen"/>
  <img src="https://raw.githubusercontent.com/LumiROM/LumiROM/main/changelogs/screenshots/ui9/Software_info.jpg" width="30%" alt="Software info"/>
</p>

**LumiFota — the built-in OTA updater, with the One UI 9 Software Update look:**

<p align="center">
  <img src="https://raw.githubusercontent.com/LumiROM/LumiROM/main/changelogs/screenshots/ui9/lumifota/02-available.png" width="30%" alt="LumiFota: update available"/>
  <img src="https://raw.githubusercontent.com/LumiROM/LumiROM/main/changelogs/screenshots/ui9/lumifota/03-downloading.png" width="30%" alt="LumiFota: downloading"/>
  <img src="https://raw.githubusercontent.com/LumiROM/LumiROM/main/changelogs/screenshots/ui9/lumifota/04-ready.png" width="30%" alt="LumiFota: ready to install"/>
</p>

---

## Projects

<table>
  <tr>
    <td colspan="2" align="center">
      <h3>LumiROM</h3>
      <p><b>The core.</b> Custom ROM that downloads Samsung firmware, applies debloat, Knox patches, performance tweaks and EROFS packaging — via GitHub Actions or local build.</p>
      <p><sub>One UI 9 • 5 devices • 150+ apps removed • AI-free by default</sub></p>
      <a href="https://github.com/LumiROM/LumiROM">
        <img src="https://img.shields.io/badge/LumiROM-Custom_ROM-7C3AED?style=for-the-badge&logo=android&logoColor=white" alt="LumiROM">
      </a>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <h3>LumiFota</h3>
      <p><b>OTA client for LumiROM.</b> Built from scratch with the One UI 9 Software Update look, it checks for updates, downloads the ROM, verifies SHA-256 and triggers installation in recovery. It replaces the discontinued Cloudy app.</p>
      <p><sub>Android app • One UI 9 Software Update UI • Privileged system app</sub></p>
      <img src="https://img.shields.io/badge/LumiFota-OTA_Updater-2563EB?style=for-the-badge&logo=android&logoColor=white" alt="LumiFota">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <h3>LumiROM Page</h3>
      <p><b>Official documentation site.</b> Sphinx-powered docs covering supported devices, features, build methods and changelogs.</p>
      <p><sub>HTML • Sphinx • Hosted on GitHub Pages</sub></p>
      <a href="https://lumirom.qzz.io">
        <img src="https://img.shields.io/badge/LumiROM_Page-Docs-DB2777?style=for-the-badge&logo=sphinx&logoColor=white" alt="LumiROM Page">
      </a>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <h3>A32 Useful Things</h3>
      <p><b>Galaxy A32 dev resources.</b> Community-driven collection of custom recoveries (TWRP, OFOX, SHRP, PBRP), ADB/Fastboot installers, Odin, drivers and technical docs for the A325 series.</p>
      <p><sub>Galaxy A32 • A325F / A325M • MediaTek Helio G80</sub></p>
      <a href="https://github.com/LumiROM/a32-useful-things">
        <img src="https://img.shields.io/badge/a32_useful_things-Dev_Resources-0EA5E9?style=for-the-badge&logo=github&logoColor=white" alt="A32 Useful Things">
      </a>
    </td>
  </tr>
</table>

---

<div align="center">

## Supported Devices

| Device | Model | Fingerprint |
| :--- | :---: | :---: |
| Galaxy A22 | SM-A225F | Side-FP |
| Galaxy A32 | SM-A325F | FOD |
| Galaxy A32 | SM-A325M | FOD |
| Galaxy F22 | SM-E225F | Side-FP |
| Galaxy M32 | SM-M325F | FOD |

Base firmware: **Galaxy A34 (SM-A346B)**.

</div>

---

## Highlights

<table>
  <tr>
    <td width="50%"><h4>Performance-first</h4><p>150+ apps removed · Deodexed · EROFS · VoLTE fix · CPU/GPU tuning · FBE/FDE disabled · SELinux fixes · Init tweaks</p></td>
    <td width="50%"><h4>Knox Patches (no root)</h4><p>Secure Folder · Samsung Health · Samsung Flow · SmartThings · Auto Blocker · Secure Wi-Fi · Private Share · Samsung Cloud</p></td>
  </tr>
  <tr>
    <td width="50%"><h4>Build Pipeline</h4><p>GitHub Actions (cloud) or local build · Firmware cache · Auto-detect One UI version · HuggingFace / GoFile upload · EROFS output</p></td>
    <td width="50%"><h4>OTA Updates</h4><p>LumiFota checks, downloads, verifies (SHA-256) and installs updates from recovery — no need to reflash manually.</p></td>
  </tr>
</table>

---

## Quick Start

**Just want the ROM?**
Get the latest flashable ZIP from the [Telegram channel](https://t.me/LumiROMs) and flash via LumiFota, recovery or ADB sideload.

**Want to build it yourself?**

```bash
# Local build
git clone https://github.com/LumiROM/LumiROM.git
cd LumiROM
bash build_local.sh -s SM-A325F -c EUX -i 353117555323497
```

AI is disabled by default; add `--ai` if you want to build with Galaxy AI.

Or fork the repo and run the **LumiROM Tools** workflow from the Actions tab.

---

## Community

[![Telegram](https://img.shields.io/badge/Telegram-LumiROMs-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/LumiROMs)
[![GitHub Issues](https://img.shields.io/badge/GitHub-Issues-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LumiROM/LumiROM/issues)
[![Documentation](https://img.shields.io/badge/Docs-Official_Site-DB2777?style=for-the-badge&logo=readthedocs&logoColor=white)](https://lumirom.qzz.io)

> ⚠️ **Flashing a custom ROM erases your data.** Back up first, and follow the install guide in the [docs](https://lumirom.qzz.io).
>
> Found a bug? [Report it here](https://github.com/LumiROM/LumiROM/issues) — include your device model, build version and logs if you can.

---

<div align="center">

Made with passion by [Luminous418](https://github.com/Luminous418)

</div>
