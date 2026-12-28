# 🎬 BeatCut — Graba reels de tu DAW, gratis

**BeatCut** es una app gratuita pa' productores: graba clips verticales de tu pantalla (FL Studio, Ableton, Logic, lo que uses) con el audio directo de tu DAW, y te entrega un reel listo pa' Instagram/TikTok en **1080×1920 con audio potente (-14 LUFS)**.

- ✅ **Gratis de verdad** — sin cuenta, sin límites de reels, sin marca de agua
- ✅ **Windows y Mac** (Mac universal: Apple Silicon e Intel)
- ✅ **BeatCut Ear** — plugin VST3 incluido pa' capturar el audio directo del master de tu DAW
- ✅ Marco flotante simple que se mueve y se redimensiona de los 4 lados
- ✅ Modos **Pantalla / Visuales / Video**, editor básico, QR pa' bajar el reel al teléfono
- ✅ Español / English, tema claro y oscuro

Creado por **[@nickyrosaypr](https://instagram.com/nickyrosaypr)** pa' productores como él. 🇵🇷

---

## ⬇️ Descargar

Ve a la pestaña **[Releases](../../releases)** de este repositorio y baja el archivo de tu sistema:

| Tu computadora | Archivo | Tamaño |
|---|---|---|
| 🪟 Windows 10/11 (64-bit) | `BeatCut-2.1.14-win-x64.zip` | 42 MB |
| 🍎 Mac (Apple Silicon o Intel, macOS 13+) | `BeatCut-macOS.zip` | 66 MB |
| 🎧 Solo el plugin (Windows) | `BeatCut-Ear-1.0.3-win-x64.zip` | 114 KB |

> El plugin BeatCut Ear **ya viene incluido** dentro de los paquetes de Windows y Mac. No tienes que bajarlo aparte.

---

## 🪟 Instalación en Windows

1. Descomprime `BeatCut-2.1.14-win-x64.zip` (clic derecho → **Extraer todo**).
2. Abre la carpeta y haz doble clic en **BeatCut.exe**.
3. Si Windows muestra *"Windows protegió tu PC"* (SmartScreen): clic en **Más información** → **Ejecutar de todas formas**. Pasa porque la app es gratis y no tiene firma comercial de Microsoft — es segura.
4. **Plugin Ear:** copia la carpeta `BeatCut Ear.vst3` a `C:\Program Files\Common Files\VST3\` (te pedirá permiso de administrador: dale **Sí**).

## 🍎 Instalación en Mac

1. Descomprime `BeatCut-macOS.zip`.
2. **Doble clic en `Instalar BeatCut.command`** — él solo instala la app en Aplicaciones, instala el plugin, quita la cuarentena de macOS y abre BeatCut. Cero terminal.
   - Si macOS bloquea el instalador la primera vez: clic derecho → **Abrir** → **Abrir**.
3. Cuando BeatCut lo pida, concede **Grabación de pantalla** en *Ajustes del Sistema → Privacidad y seguridad → Grabación de pantalla* (y Micrófono si lo vas a usar). Puede pedir cerrar y reabrir la app una vez.

> La app está firmada como `nickyrosaypr` pero no notarizada por Apple (eso cuesta $99/año). Por eso el paso del instalador — hace el trabajo sucio por ti.

---

## 🎧 Configurar BeatCut Ear en FL Studio

1. FL Studio → **Options → Manage plugins → Find installed plugins**.
2. Busca **BeatCut Ear**, márcalo como favorito (⭐).
3. En el **Mixer**, canal **Master**, añade **BeatCut Ear** en un slot vacío. Déjalo ahí siempre — no altera tu sonido, solo escucha.
4. Abre BeatCut y dale play al beat: el indicador **Ear** se queda fijo y activo. Ya estás grabando audio directo del DAW.

*(En otros DAW es igual: busca el VST3 y ponlo en el master. En Logic no hay VST3 — usa el audio del sistema que BeatCut captura automáticamente.)*

---

## 🎬 Grabar tu primer reel

1. Abre tu DAW y BeatCut. El **marco flotante** aparece sobre tu pantalla.
2. **Arrastra el marco** por la parte de arriba pa' apuntar a lo que quieres grabar. Redimensiona desde cualquier lado o esquina. El botón **↺** lo devuelve a su forma natural.
3. Dale **Grabar** (en el marco o en la app). Toca tu beat. Dale **Pausar** cuando termines el clip.
4. Mueve el marco y graba más clips si quieres — cada clip sale de donde el marco estaba.
5. Dale **Terminar reel**: BeatCut une los clips, sube el audio a nivel de red social y guarda el MP4 en tu carpeta de Videos.
6. En la pestaña **Reels** tienes un **código QR** pa' bajar el reel directo a tu teléfono por Wi-Fi.

**Modos:** **Pantalla** graba dentro del marco · **Visuales** genera visuales que reaccionan a tu audio · **Video** graba pantalla completa y abre el editor pa' recortar.

---

## ❓ Problemas comunes

**Windows dice "Windows protegió tu PC"** → *Más información → Ejecutar de todas formas*. Normal en apps gratis sin firma comercial.

**Mac dice que la app está "dañada" o no se puede abrir** → Usa el instalador `Instalar BeatCut.command` (doble clic). Si lo bloquea: clic derecho → Abrir → Abrir.

**Mac no graba la pantalla / sale negro** → Falta el permiso: *Ajustes del Sistema → Privacidad y seguridad → Grabación de pantalla* → activa BeatCut, cierra y reabre la app.

**Dice "ffmpeg missing"** → No debe pasar: ffmpeg viene **incluido** en ambos paquetes. Si pasa, baja el paquete de nuevo desde Releases.

**El indicador Ear se conecta y desconecta** → Actualiza a esta versión (2.1.14 + Ear 1.0.3): ese bug quedó arreglado. Verifica que el plugin esté en el master y BeatCut abierto.

**El reel se oye bajito** → Activa *"Audio potente (-14 LUFS)"* en Ajustes (viene encendido). Y usa el Ear pa' audio directo del DAW en vez del micrófono.

**¿Necesito cuenta o pagar algo?** → No. Gratis, sin cuenta, sin límites, sin marca de agua. Pa' siempre.

---

## 🔐 Verificar descargas (opcional, pa' techies)

SHA-256 de los archivos de la v2.1.14:

| Archivo | SHA-256 |
|---|---|
| `BeatCut-2.1.14-win-x64.zip` | `4218157a04da326102bf524b2e22394eaa73e3afff8833af02a84ff073a13d4d` |
| `BeatCut-macOS.zip` | `6b593d25e6f566c416582d572f43e25c8b8a07d8ca962425f2bde2cd07c2dcee` |
| `BeatCut-Ear-1.0.3-win-x64.zip` | `3a85e28c8a148458363f61d46d0265d2ec11fd67877810fc64bbc131f0580a8e` |
| `BeatCut-2.1.14-source.zip` | `24be8d6b2029e43d634b698b6ed86e0ae651266b8bc8e79832932c951f9b07dd` |

## 📜 Licencia

MIT — úsalo, compártelo, modifícalo. Ver [LICENSE](LICENSE) y [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) (ffmpeg, Tauri, etc.).

Hecho con ❤️ en Puerto Rico por **nickyrosaypr**.

---

# 🎬 BeatCut — Record reels from your DAW, free

**BeatCut** is a free app for music producers: record vertical clips of your screen (FL Studio, Ableton, Logic, whatever you use) with audio straight from your DAW, and get a reel ready for Instagram/TikTok in **1080×1920 with loud, social-ready audio (-14 LUFS)**.

- ✅ **Truly free** — no account, no reel limits, no watermark
- ✅ **Windows and Mac** (universal Mac: Apple Silicon + Intel)
- ✅ **BeatCut Ear** — included VST3 plugin to capture audio directly from your DAW master
- ✅ Simple floating frame, move/resize from all 4 sides
- ✅ **Screen / Visuals / Video** modes, basic editor, QR code to download reels to your phone
- ✅ Spanish / English, light and dark theme

Created by **[@nickyrosaypr](https://instagram.com/nickyrosaypr)** for producers like him. 🇵🇷

## ⬇️ Download

Go to the **[Releases](../../releases)** tab and download your system:

| Your computer | File | Size |
|---|---|---|
| 🪟 Windows 10/11 (64-bit) | `BeatCut-2.1.14-win-x64.zip` | 42 MB |
| 🍎 Mac (Apple Silicon or Intel, macOS 13+) | `BeatCut-macOS.zip` | 66 MB |
| 🎧 Plugin only (Windows) | `BeatCut-Ear-1.0.3-win-x64.zip` | 114 KB |

> BeatCut Ear is **already included** in both Windows and Mac packages.

## 🪟 Windows install

1. Unzip `BeatCut-2.1.14-win-x64.zip` (right-click → **Extract All**).
2. Double-click **BeatCut.exe**.
3. If SmartScreen says *"Windows protected your PC"*: click **More info** → **Run anyway**. Normal for free apps without a commercial Microsoft signature.
4. **Ear plugin:** copy `BeatCut Ear.vst3` to `C:\Program Files\Common Files\VST3\` (allow admin).

## 🍎 Mac install

1. Unzip `BeatCut-macOS.zip`.
2. **Double-click `Instalar BeatCut.command`** — it installs the app, installs the plugin, removes macOS quarantine, and opens BeatCut. No terminal.
   - If macOS blocks the installer: right-click → **Open** → **Open**.
3. Grant **Screen Recording** when asked (*System Settings → Privacy & Security → Screen Recording*), then reopen the app if prompted.

## 🎧 BeatCut Ear in FL Studio

1. **Options → Manage plugins → Find installed plugins**, favorite **BeatCut Ear**.
2. Put it on the **Master** channel in the Mixer and leave it there — it doesn't change your sound, it just listens.
3. Open BeatCut, press play: the **Ear** indicator stays on. You're recording direct DAW audio.

## 🎬 Record your first reel

1. Drag the floating frame over what you want to record; resize from any side; **↺** resets it.
2. Hit **Record**, play your beat, **Pause** to end the clip. Move the frame and record more clips.
3. Hit **Finish reel** — clips are joined, audio is leveled for social media, MP4 saved to your Videos folder.
4. Use the **QR code** in the Reels tab to download it to your phone over Wi-Fi.

## ❓ FAQ

**SmartScreen / Gatekeeper warnings?** Normal for free unsigned-by-Apple/Microsoft apps. Windows: *More info → Run anyway*. Mac: use the included installer.
**Black recording on Mac?** Grant Screen Recording permission and reopen the app.
**"ffmpeg missing"?** ffmpeg is bundled in both packages — re-download from Releases if you see this.
**Ear connecting/disconnecting?** Fixed in 2.1.14 + Ear 1.0.3 — update.
**Account or payment?** None. Free forever, no watermark, no limits.

## 📜 License

MIT. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Made with ❤️ in Puerto Rico by **nickyrosaypr**.
