<div align="center">

# GTA 5 Boost Optimizer

**Stabilize FPS and reduce input lag with one-click presets.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)](https://github.com/microsoft/windows)
[![Category](https://img.shields.io/badge/Type-Optimizer-green)](https://github.com/topics/game-optimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)

</div>

You lose a heist finale because the frame rate drops during the explosion. The car clips through the wall while you stutter. This tool locks your settings to prioritize fluidity over visual noise.

## 🚀 Quick start

1. Get the archive from the Download section below.
2. Extract the folder to a location outside of Program Files.
3. Run `Install.exe` as administrator with the game closed.
4. Click "Apply Preset" and launch GTA 5.

No compiler. No driver. Just a configuration switcher.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows flags unsigned executables. Add the extraction folder to your antivirus exclusions before running.
*   **VC++ Redistributable:** If the app refuses to start, install the latest Visual C++ redistributable package.
*   **Close Overlays:** Disable Discord, MSI Afterburner, and RivaTuner overlays to prevent hook conflicts.
*   **Window Mode:** Use Borderless Windowed mode in GTA 5 settings if the overlay does not appear or if alt-tabbing crashes the game.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| ⚡ **One-Click Presets** | Switch between "Competitive", "Balanced", and "Visuals" in under 1 second. |
| 💾 **Config Backup** | Auto-saves your original `settings.xml` before any changes are made. |
| 🎮 **Graphics Tweak** | Disables MSAA, lowers reflection quality, and disables motion blur automatically. |
| 🌐 **Network Fix** | Applies registry tweaks to reduce packet loss and stabilize NAT type. |
| 🧹 **Background Clean** | Suspends non-essential background processes to free up CPU cycles for GTA V. |
| 🔄 **One-Click Revert** | Restores your exact previous settings if the new profile feels wrong. |

## ⚙️ Settings that matter

*   **Reflection Quality:** Set to "Normal" or "Low". High reflections consume disproportionate GPU resources in Los Santos.
*   **MSAA:** Always disable. FXAA is sufficient for edge smoothing without the heavy performance hit.
*   **Population Density:** Keep at 50-70%. Max density causes CPU bottlenecks in busy areas like Legion Square.
*   **Shader Quality:** Set to "Normal". The visual difference is minimal during high-speed chases, but the FPS gain is significant.

## 🙋 Who it's for

*   **Laptop Users:** Struggling to maintain 30 FPS on integrated or entry-level GPUs.
*   **Competitive Players:** Needing consistent frame times for precise driving and shooting.
*   **Older Hardware:** Running GTX 900/1000 series cards that choke on modern updates.
*   **Streamers:** Wanting a stable baseline for encoding without manual tweaking every session.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 or 11 (64-bit) |
| **Runtime** | .NET Framework 4.8 |
| **Rights** | Admin rights required for registry and process management |
| **Anti-Cheat** | Works alongside Rockstar Anti-Cheat (user-space only) |
| **Disk** | < 10 MB footprint |

## 💡 Tips

*   **Test in Story Mode:** Apply presets in Story Mode first to ensure stability before joining Online sessions.
*   **Update Graphics Drivers:** Ensure your GPU drivers are current; this tool optimizes settings, not drivers.
*   **Monitor Temps:** If you use the "Aggressive" CPU preset, monitor your temperatures. It prioritizes clock speeds.
*   **Custom Tweaks:** Edit the `presets.json` file if you want to define your own specific values for grass quality or particle density.

> Anti-cheat systems change. Keep settings conservative. Test on an account you can afford to lose. This tool modifies local configuration files and registry keys only.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool does not inject code into the game process. It modifies local configuration files and Windows registry keys, similar to manual tweaking. However, Rockstar's anti-cheat is opaque. Use at your own risk.
</details>

<details>
<summary>Why does Defender flag it?</summary>
The executable is unsigned. Antivirus software often flags small, unsigned utilities that interact with system settings. Add an exclusion for the folder to stop this.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. It needs admin access to modify registry keys for network tweaks and to suspend background processes effectively.
</details>

<details>
<summary>Does it survive a game update?</summary>
Game updates may reset `settings.xml`. You will need to re-apply the preset after a major game patch. The backup feature helps you restore your pre-update state if needed.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Yes. Edit the `presets.json` file in the installation directory. Follow the existing structure to define new combinations of graphics and network settings.
</details>

<details>
<summary>Where are configs stored?</summary>
Your original settings are backed up in the `backup` folder within the tool's directory. The active settings are written to your Documents\Rockstar Games\GTA V folder.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on click** | Run as Administrator. Check if another app is locking `settings.xml`. |
| **Game crashes on launch** | Revert to backup using the tool. Verify game files via Steam/Epic/Rockstar Launcher. |
| **Settings ignored** | Ensure the game is fully closed before applying. Check file permissions on `settings.xml`. |

## 📥 Download

1. Download the latest archive from the link below.
2. Extract all files to a new folder.
3. Run `GTAVBoost.exe` as administrator.

👉 **[Get the latest build](https://gta5.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Rockstar Games.
