🌐 [English](README.md) | [Español](README.es.md)

![BeatCut](banner.webp)

# 🎬 BeatCut — Record reels from your DAW, free

**BeatCut** is a free app for music producers: record vertical clips of your screen (FL Studio, Ableton, Logic, whatever you use) with audio straight from your DAW, and get a reel ready for Instagram/TikTok in **1080×1920 with loud, social-ready audio (-14 LUFS)**.

- ✅ **Truly free** — no account, no reel limits, no watermark
- ✅ **Windows and Mac** (universal Mac: Apple Silicon + Intel)
- ✅ **BeatCut Ear** — included VST3 plugin to capture audio directly from your DAW master
- ✅ Simple floating frame that moves and resizes from all 4 sides
- ✅ **Screen / Visuals / Video** modes, basic editor, QR code to download reels to your phone
- ✅ Spanish / English, light and dark theme

Created by **[@nickyrosaypr](https://instagram.com/nickyrosaypr)** for producers like him. 🇵🇷

---

## ⬇️ Download

Go to the **[Releases](../../releases)** tab of this repository and download the file for your system:

| Your computer | File | Size |
|---|---|---|
| 🪟 Windows 10/11 (64-bit) | `BeatCut-2.1.14-win-x64.zip` | 42 MB |
| 🍎 Mac (Apple Silicon or Intel, macOS 13+) | `BeatCut-macOS.zip` | 66 MB |
| 🎧 Plugin only (Windows) | `BeatCut-Ear-1.0.3-win-x64.zip` | 114 KB |

> BeatCut Ear is **already included** inside both the Windows and Mac packages. You don't need to download it separately.

---

## 🪟 Windows install

1. Unzip `BeatCut-2.1.14-win-x64.zip` (right-click → **Extract All**).
2. Open the folder and double-click **BeatCut.exe**.
3. If Windows shows *"Windows protected your PC"* (SmartScreen): click **More info** → **Run anyway**. This happens because the app is free and doesn't have a commercial Microsoft signature — it's safe.
4. **Ear plugin:** copy the `BeatCut Ear.vst3` folder to `C:\Program Files\Common Files\VST3\` (it will ask for administrator permission: click **Yes**).

## 🍎 Mac install

1. Unzip `BeatCut-macOS.zip`.
2. **Double-click `Instalar BeatCut.command`** — it installs the app into Applications, installs the plugin, removes the macOS quarantine, and opens BeatCut. No terminal needed.
   - If macOS blocks the installer the first time: right-click → **Open** → **Open**.
3. When BeatCut asks, grant **Screen Recording** in *System Settings → Privacy & Security → Screen Recording* (and Microphone if you'll use it). It may ask you to close and reopen the app once.

> The app is signed as `nickyrosaypr` but not notarized by Apple (that costs $99/year). That's why the installer step exists — it does the dirty work for you.

---

## 🎧 Set up BeatCut Ear in FL Studio

1. FL Studio → **Options → Manage plugins → Find installed plugins**.
2. Find **BeatCut Ear** and mark it as a favorite (⭐).
3. In the **Mixer**, on the **Master** channel, add **BeatCut Ear** to an empty slot. Leave it there always — it doesn't change your sound, it just listens.
4. Open BeatCut and press play on your beat: the **Ear** indicator stays on. You're now recording direct DAW audio.

*(In other DAWs it's the same: find the VST3 and put it on the master. Logic doesn't support VST3 — use the system audio BeatCut captures automatically.)*

---

## 🎬 Record your first reel

1. Open your DAW and BeatCut. The **floating frame** appears over your screen.
2. **Drag the frame** by its top bar to aim at what you want to record. Resize from any side or corner. The **↺** button resets it to its natural shape.
3. Hit **Record** (on the frame or in the app). Play your beat. Hit **Pause** when the clip is done.
4. Move the frame and record more clips if you want — each clip captures wherever the frame was.
5. Hit **Finish reel**: BeatCut joins the clips, levels the audio for social media, and saves the MP4 to your Videos folder.
6. In the **Reels** tab there's a **QR code** to download the reel straight to your phone over Wi-Fi.

**Modes:** **Screen** records inside the frame · **Visuals** generates visuals that react to your audio · **Video** records full screen and opens the editor to trim.

---

## ❓ Common problems

**Windows says "Windows protected your PC"** → *More info → Run anyway*. Normal for free apps without a commercial signature.

**Mac says the app is "damaged" or can't be opened** → Use the `Instalar BeatCut.command` installer (double-click). If macOS blocks it: right-click → Open → Open.

**Mac doesn't record the screen / recording is black** → Missing permission: *System Settings → Privacy & Security → Screen Recording* → enable BeatCut, then close and reopen the app.

**It says "ffmpeg missing"** → That shouldn't happen: ffmpeg is **bundled** in both packages. If it does, download the package again from Releases.

**The Ear indicator keeps connecting and disconnecting** → Update to this version (2.1.14 + Ear 1.0.3): that bug is fixed. Make sure the plugin is on the master and BeatCut is open.

**The reel sounds quiet** → Turn on *"Loud audio (-14 LUFS)"* in Settings (it's on by default). And use Ear for direct DAW audio instead of the microphone.

**Do I need an account or to pay anything?** → No. Free, no account, no limits, no watermark. Forever.

---

## 🔐 Verify downloads (optional, for techies)

SHA-256 of the v2.1.14 files:

| File | SHA-256 |
|---|---|
| `BeatCut-2.1.14-win-x64.zip` | `4218157a04da326102bf524b2e22394eaa73e3afff8833af02a84ff073a13d4d` |
| `BeatCut-macOS.zip` | `6b593d25e6f566c416582d572f43e25c8b8a07d8ca962425f2bde2cd07c2dcee` |
| `BeatCut-Ear-1.0.3-win-x64.zip` | `3a85e28c8a148458363f61d46d0265d2ec11fd67877810fc64bbc131f0580a8e` |
| `BeatCut-2.1.14-source.zip` | `24be8d6b2029e43d634b698b6ed86e0ae651266b8bc8e79832932c951f9b07dd` |

## 📜 License

MIT — use it, share it, modify it. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) (ffmpeg, Tauri, etc.).

Made with ❤️ in Puerto Rico by **nickyrosaypr**.
