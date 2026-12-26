<div align="center">

<img src="public/our-ai-hub-logo-rounded.png" alt="Our AI Hub" width="128" height="128" />

# Our AI Hub

### One app. Every AI account. Zero tab chaos.

A free, local-first multi-account hub for **Muse** and other AI services on
**Android** and **Windows** — isolated sessions per account, no browser tab
clutter, no ads, no extra sign-up.

Free & open source · Built with **Tauri 2**, **Rust**, and **React**

</div>

---

## Features

- **Multi-account hub** — run multiple AI accounts in one clean workspace,
  with Work / Personal / Research / Creator category tags.
- **Isolated containers** — every account gets its own isolated session
  storage, so logins never mix.
- **Broadcast & compare** — send one prompt across accounts and compare
  answers side by side.
- **Privacy PIN lock** — protect logged-in sessions with a local PIN.
  Zero telemetry, zero ads.
- **Per-account proxies** — assign HTTP/HTTPS/SOCKS5 proxies per account.
- **Prompt templates & notebook** — reusable prompts and saved notes.

## Status

Our AI Hub is at **v1.0.0** (rebrand release). Signed Android and Windows
builds will be published on the
[Releases page](https://github.com/MDTowfiqul/our-ai-hub/releases) once the
release pipeline is set up. Until then, build from source below.

## Building from source

Frontend (Node.js 22+):

```bash
npm ci
npm run build
```

Android APK (JDK 17 + Android SDK/NDK + Rust `aarch64-linux-android`):

```bash
npm ci
npm run tauri -- android init --ci --skip-targets-install
npm run tauri -- android build --apk --target aarch64
```

Windows desktop (Rust + MSVC Build Tools + WebView2): see the Tauri
configuration in `src-tauri/`.

## Credits

Our AI Hub is a fork of
[MusePrime](https://github.com/shihabx01/museprime) by
**Shihab Mahmud**, which itself builds on the Diehao
multi-agent-account-manager project. Thank you to the original authors.

Our AI Hub is an independent open-source project and is not affiliated with
or endorsed by Meta, OpenAI, Anthropic, Google, DeepSeek, or xAI.

## License

Licensed under the **Apache License 2.0** — see [LICENSE](LICENSE).

---

Part of the **Our Family** family of apps by
[Md. Towfiqul Islam](https://github.com/MDTowfiqul).
