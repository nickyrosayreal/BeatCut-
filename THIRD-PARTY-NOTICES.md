# Third-party notices

- **Tauri 2** — MIT / Apache-2.0. https://tauri.app
- **WebView2 Runtime** — Microsoft; ships with Windows 11 / Edge. The
  installer uses the download bootstrapper if it is missing.
- **ffmpeg** — GPL build (gyan.dev essentials: libx264, h264_nvenc, AAC,
  full filter set). Included in the portable ZIP with its license
  (`resources/ffmpeg-LICENSE.txt`), or downloaded on first use from
  https://www.gyan.dev/ffmpeg/builds/ . Source: https://ffmpeg.org
- **qrcode-generator** (Kazuhiko Arase) — MIT, vendored in `src/vendor/`
  with attribution in the file header.
- Rust crates (serde, base64, windows, image, Tauri plugins) — MIT /
  Apache-2.0; see `src-tauri/Cargo.lock` for the full list.
