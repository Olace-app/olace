# Olace

**AI that runs at home and travels with you.**

Run AI on your computer and use it from your phone, laptop, browser or terminal, even when you’re away. With [Olace Bridge](#olace-bridge), your other AI apps can use remote models from your paired devices as if they were local. Pair your devices for free with a tap or QR code. No VPN or port forwarding. The connection is end-to-end encrypted.

<p>
  <img src="assets/1-models.png" width="32%" alt="A model on a computer at home, answering on a phone">
  <img src="assets/2-files-manage.png" width="32%" alt="The shared folders and the installed models of a paired computer, opened on a phone">
  <img src="assets/3-pairing.png" width="32%" alt="The encryption numbers for a paired computer">
</p>

Olace works with the models you already have in Ollama, LM Studio and llama.cpp, as well as GGUF files from Hugging Face. On a computer with no models, it recommends one that fits the hardware and sets it up, then [tunes its settings](https://www.olace.app/docs/hardware) over time so it runs at its best on your computer.

[Website](https://www.olace.app) · [Docs](https://www.olace.app/docs) · [Quickstart](https://www.olace.app/docs/quickstart) · [Pricing](https://www.olace.app/pricing)

## Download

| Platform | Get it | Requirements |
|---|---|---|
| Windows | [Download for Windows](https://www.olace.app/download/app/windows) | Windows 10 or 11, x64 |
| Mac | [Download for Mac](https://www.olace.app/download/app/macos) | macOS 12 or later, Apple silicon and Intel |
| Linux | [Download for Linux](https://www.olace.app/download/app/linux/deb) | Ubuntu 22.04+, Debian 12+, x64 |
| iPhone | [App Store](https://apps.apple.com/app/olace/id6785191916) | iOS 16 or later |
| Android | [Google Play](https://play.google.com/store/apps/details?id=app.olace) | Android 7.0 or later |
| Web | [app.olace.app](https://app.olace.app) | Any modern browser |

All downloads and other package formats are on the [download page](https://www.olace.app/download).

### Command line

Install the background service and the `olace` command without the desktop app, for a home server or a rented GPU instance.

Linux and macOS:

```sh
curl -fsSL https://olace.app/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://www.olace.app/install.ps1 | iex
```

Then run `olace setup`. See [Headless and cloud hosts](https://www.olace.app/docs/headless).

## How it works

1. A computer runs the models through Ollama, LM Studio or llama.cpp. Leave it awake and online.
2. Pair a phone, a browser or another computer. The free Local plan lets you pair three devices.
3. Choose the model marked with the computer’s name and ask. On the same Wi-Fi the devices connect directly. Away from home, a relay carries the encrypted messages.

Use Ollama, LM Studio or llama.cpp away from home with no VPN, no public URL and no open port. See [how the connection works](https://www.olace.app/docs/pairing#how-the-connection-works).

## What you can do

- **Pick up where you left off.** Start a conversation on your computer and continue it on your phone. Only your devices can read synced conversations. Sync is included with Plus and above.
- **Shared folders.** Attach a file you left on your computer to a conversation on your phone.
- **Python sandbox.** The model can check its math, analyze data and chart trends. The code runs in an isolated workspace.
- **Web search and research.** Search the web with sources, or ask for a report with charts and citations.
- **Documents and slides.** Create illustrated PDFs and slide decks.
- **Manage models remotely.** Install or remove models on a paired computer from your phone.
- **Beyond your hardware.** Switch between local models and leading cloud models in the same conversation. Olace works with providers based in Europe and the US and requests zero data retention for every model call. You can use your own API keys, even on the free plan.
- **Direct Mode.** Run a conversation on a local or paired model with online tools and cloud models off.

## Olace Bridge

Claude Code, Codex, your editor and other AI apps can use local models on your computer and remote models across your [paired network](https://www.olace.app/docs/pairing), end to end encrypted, as if they were local.

On your home PC or rented server, you only install Olace, sign in and pair it once. There’s no server to run there, and no port, VPN, public URL or API key to set up.

[Olace Bridge](https://www.olace.app/docs/bridge) speaks the OpenAI and Anthropic APIs on one local address, so any app that accepts an OpenAI-compatible or Anthropic-compatible endpoint works with it. Bridge is free on every plan.

```sh
olace bridge on
curl http://127.0.0.1:5578/v1/models
```

[API examples](https://www.olace.app/docs/bridge#examples) · [Connect Claude Code or Codex CLI](https://www.olace.app/docs/bridge#claude-code-and-codex-cli)

## Security and open source

These Olace repositories are open source, including the encryption libraries the apps ship with.

| Repository | What you’ll find |
|---|---|
| [olace-e2ee-go](https://github.com/Olace-app/olace-e2ee-go) | End-to-end encryption for device connections in the Olace daemon |
| [olace-crypto-dart](https://github.com/Olace-app/olace-crypto-dart) | Encrypted sync, the PIN vault and recovery keys in the Olace app |
| [transparency](https://github.com/Olace-app/transparency) | Our security white paper, what our servers store, the metrics catalog and test vectors |
| [skills](https://github.com/Olace-app/skills) | Skills that let coding agents set up and use Olace |

## Feedback and support

This repository is for downloads, issues and discussions.

- **Found a bug?** [Open an issue](https://github.com/Olace-app/olace/issues). Include your platform, the Olace version and the runtime you use.
- **A question or an idea?** [Start a discussion](https://github.com/Olace-app/olace/discussions).
- **Something about your account or a payment?** Email [support@olace.app](mailto:support@olace.app). Please keep account details out of public issues.
- **News and updates?** Follow [@OlaceApp](https://x.com/OlaceApp) on X.
- **A security issue?** Email [security@olace.app](mailto:security@olace.app). See our [security policy](https://github.com/Olace-app/transparency/blob/main/SECURITY.md).

Own the intelligence. Keep the convenience.
