# BlueOrbit Vela

> **The full source code is coming.** Today this repository holds Vela's releases (the downloads), its documentation
> and its licence. The complete source code will be published here once it has been cleaned up for public release.
> Follow [@blue0orbit on X](https://x.com/blue0orbit) to know when.

![BlueOrbit Vela's dashboard: Qwen4-35B-A3B answering at 148.9 tokens a second on one RTX 4090 laptop](docs/img/dashboard.png)

BlueOrbit Vela runs large AI language models on your own Windows PC. One PC is enough, and several of your PCs can work
together: each runs its own model, or a copy of one.

You chat with the models in your web browser, and your other apps (coding agents, chat apps, scripts) can use them
through one local, OpenAI-compatible address. There is no account and no cloud service: everything runs on your PCs.

BlueOrbit Vela's own engines include Project Maya's work. Its Mistral 5 Nano engine (`maya-nemochonk`, which runs
NemoChonk-Nano-95B-A7B on NVIDIA RTX 30 and 40 cards in this version) is credited:
**Mistral 5 Nano engine by Peasant Smith / Project Maya - https://github.com/mw00/project-maya** (Project Maya
Attribution License 1.0).

**Status: 0.0.44 is the first public version.** Download it from BlueOrbit's GitHub releases:
https://github.com/blue0orbit/vela/releases/latest. Setup is not signed with a code-signing certificate, so Windows may
warn about it (see "If Windows warns you" below), and so far BlueOrbit has tested Vela on its own PCs only (see "Which
models work" below).

News, speed results and what is coming next: follow BlueOrbit on X, [@blue0orbit](https://x.com/blue0orbit).

> [!IMPORTANT]
> **Free for personal, academic, evaluation and commercial use under USD 1M.** BlueOrbit Vela is under the Business
> Source License 1.1 with BlueOrbit's Additional Use Grant ([LICENSE](LICENSE)). It is free for personal use, academic
> teaching and research, evaluating and testing at any size, and work use by people and organisations with under
> USD 1M in revenue, funding or yearly budget, also inside their own products. At USD 1M or more, or to offer Vela or
> its models to others as a hosted API or service, you need a commercial licence: see [ENTERPRISE.md](ENTERPRISE.md).
> Each model keeps its own licence, and some models do not allow commercial use.

## What it does

- **Runs models on your PC**: on an NVIDIA RTX graphics card with BlueOrbit Vela's own engines, and on any other PC (an
  older NVIDIA card or driver, AMD or Intel graphics, or no graphics card at all) with llama.cpp.
- **Uses every graphics card in a PC**, an external one (eGPU) included: each model's **Graphics card** setting picks
  **Auto**, **All cards** or one card.
- **Uses more PCs**: up to 8 in all, the main PC and 7 more, paired with a six-digit code. Each runs a whole model, a
  copy of one model (each request goes to the copy that finishes first), or a model of its own (Mixed), over your Wi-Fi
  or Ethernet. A Thunderbolt 4 or USB4 cable between two PCs makes model copies between them faster; splitting one
  model across two PCs is not in this public version yet.
- **A chat screen on your phone**: with **Share on your network** on, a phone or another device on your home network
  can open the dashboard in its browser, with a key you make. **These chats are not encrypted yet** (see "Privacy").
- **Downloads models for you** from their publishers on Hugging Face, after you accept each model's licence, and checks
  every file. **Add a model from this PC…** runs a GGUF file you already have.
- **Chat, Models, Monitor and Settings** in the browser, and one address for your other apps
  (`http://127.0.0.1:<port>`, OpenAI- and Anthropic-style APIs, with a key per app).

## Speed

Measured on BlueOrbit's own laptops with the engines and settings Vela 0.0.44 ships, always keeping 1 GiB of
graphics memory free on the card that drives the screen. Your speeds will differ: Vela only shows speeds from your
own runs.

- **Qwen4-35B-A3B: up to 364 tokens a second** on one RTX 3080 20 GB (agent-style code edits; 363.2-364.0 over two
  starts), up to 236 on a 16 GB RTX 4090 laptop.
- **Qwen4-35B-A3B on an 8 GB RTX 5070 laptop** at full 32K context: 85 tokens a second in chat, 135 on code edits.
- **NemoChonk-Nano-95B-A7B on BlueOrbit's engine:** reads a cold 4,000-token prompt at 1,321-1,356 tokens a second
  on an RTX 3080, 5.6 times Seppia v0.8.2 on the same card.
- **Back to a long conversation up to 23 times sooner:** going back to a 6,800-token chat, the first word arrives in
  0.75-0.89 seconds instead of 17.6-18.3 (NemoChonk Q4_K_M, RTX 3080, measured in the app).
- **Laptop with an eGPU:** Auto runs each model on its faster card; Qwen4 writes 202 tokens a second on an RTX 3080
  eGPU against 84 on the laptop's own RTX 5070.

![Qwen4-35B-A3B: up to 364 tokens a second on one RTX 3080](docs/img/04-chart-qwen4-3080.png)

![NemoChonk-Nano-95B on Vela's engine: 5.6 times Seppia's prompt speed on an RTX 3080](docs/img/05-chart-nemochonk-engines.png)

![Back to a long chat: first word up to 23 times sooner](docs/img/06-chart-keep-conversation.png)

More figures, each with its setup, are in the [release notes](docs/RELEASE_NOTES.md).

## What it needs

- Windows 10 or Windows 11, 64-bit.
- About 16 GB of memory or more for the smallest model in the catalogue (more memory, or a graphics card's own memory,
  lets bigger models run).
- Disk space for the models you choose: about 12 to 24 GB for a first model, up to about 131 GB for the largest.
- For Vela's own engines: an NVIDIA RTX 20 series card or newer with driver 580 or newer. GLM-5.3-Flash needs an
  RTX 40 or 50 series card. NemoChonk-Nano-95B-A7B runs on Vela's own engine on RTX 30 and 40 cards (its Q4_K_M form
  on a 20 GB RTX 3080 only) and with llama.cpp elsewhere. Every other PC runs models with llama.cpp.
- No cable: every model in this version runs on one PC, and PCs join over Wi-Fi or Ethernet.
- The internet to download the models you choose and the parts they need on your PC, and once a day to ask GitHub
  whether a newer Vela is out (you can turn that off). Once a model and its parts are on your PC, it runs without the
  internet.
- An external graphics card (eGPU) counts as another graphics card of its PC. Its Thunderbolt or USB4 link is slower
  than a slot inside a PC, so how much it helps depends on the model (see [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)).

The details, and which figures are rules rather than measurements, are in [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).

## How to install

1. Download `BlueOrbitVela-Setup-<version>.exe` from https://github.com/blue0orbit/vela/releases/latest.
2. Double-click it, read and accept the Terms of Use, and keep the answers Setup suggests (for you only, no
   administrator prompt).
3. Vela opens in your browser. It says what runs models on this PC and offers a first model that fits: accept its
   licence, let it download, then click **Start** and chat.

A second PC, an install for all users, updates and uninstalling are in the [user guide](docs/USER_GUIDE.md). An AI
agent can install and pair Vela with commands: see [docs/AGENT_INSTALL.md](docs/AGENT_INSTALL.md).

### If Windows warns you

BlueOrbit Vela is free, and BlueOrbit does not buy a code-signing certificate for it. So Windows does not know the
publisher: it may show **Windows protected your PC**, and its administrator prompt (for an install for all users) says
**Unknown publisher**. To run Setup anyway, click **More info**, then **Run anyway**. Do this only for a file you got
from https://github.com/blue0orbit/vela/releases and checked.

Vela's releases are signed with BlueOrbit's own key instead: Vela checks that signature before it installs an update.
Each release page lists the SHA-256 (a fingerprint) of every file, and so does its `SHA256SUMS.txt`. To check your
download before you run it, open PowerShell and run:

```
Get-FileHash "$env:USERPROFILE\Downloads\BlueOrbitVela-Setup-<version>.exe" -Algorithm SHA256
```

The `Hash` it prints must be the same as the SHA-256 on the release page (capital or small letters do not matter). If
it differs, delete the file and do not run it.

## Which models work

The public catalogue lists the models Vela can run once they are downloaded: Qwen3.8-Flash-Next (with its Coder, Gyro,
Swift, NVFP4 and abliterated variants), Qwen4-35B-A3B, Qwen3.6-35B-A3B, Ornith-1.5-35B-A3B, Inkling-2-Mini,
GLM-5.3-Flash and NemoChonk-Nano-95B-A7B. The "abliterated" models had their safety filters removed by the people who
published them: Vela shows a warning before you download one.

BlueOrbit has run some of these models in Vela on its own PCs (NVIDIA RTX 40 and 50 series laptop cards, and an RTX
3080 in a Thunderbolt enclosure); a model it has not run yet carries an **Untested** chip. The llama.cpp paths for
other PCs are covered by tests but have not run on such a PC yet. The speeds Vela shows come only from your own runs
on your PC: a model says "Not measured on this PC yet" until it has answered there.

## Privacy

Your chats and your models stay on your PCs, and Vela sends nothing to BlueOrbit: no telemetry, analytics or tracking.
It uses the internet for two things only: to download the models you choose (from Hugging Face) and the components
they need on your PC (from their official sources), and once a day to ask GitHub whether a newer version of Vela is
published, sending nothing about you (**Settings > Updates > Check for updates** turns that off). The Privacy Notice
lists every address ([docs/legal/PRIVACY.txt](docs/legal/PRIVACY.txt)).

> **Warning: chats from a phone or another device are not encrypted yet.** With **Share on your network** on, other
> devices reach Vela over plain HTTP: prompts, answers and the key cross your Wi-Fi or Ethernet unencrypted. Use it
> only on a home network you trust, never on public or shared Wi-Fi (user guide, "Chat from a phone or another device
> on your network"). Chats between your own paired PCs are encrypted off the cable.

Vela's keys on your disk (the PC's identity key, your API keys) are protected by Windows' file permissions and sealed
with Windows' data protection using this PC's key, so a copy of the data folder holds no key that works; a program on
this PC under your account can still open them, so turn on BitLocker or device encryption too
([SECURITY.md](SECURITY.md), "Keys at rest").

## Licence

BlueOrbit Vela's own code is under the **BlueOrbit Vela License**: the Business Source License 1.1 (BUSL-1.1) with
BlueOrbit's Additional Use Grant ([LICENSE](LICENSE); the same text is part of the [Terms of Use](docs/legal/TERMS.txt)).

- **Free:** personal use; academic teaching and research; evaluating, testing and benchmarking at any size; and
  production use, business use included, by a person or organisation whose Total Finances (the highest of yearly
  revenue, all funding raised and yearly budget, counted with its group) are under USD 1,000,000. An organisation
  that passes USD 1,000,000 has 60 days to get a commercial licence.
- **Needs a commercial licence:** production use by an organisation at USD 1,000,000 or more (or for one, as its
  contractor or host), and offering Vela or the models it runs to others as a hosted API or managed service, at any
  size. A product of your own that uses Vela inside it is not a hosted service: under USD 1,000,000 it is free. See
  [ENTERPRISE.md](ENTERPRISE.md), or write to the contact address in the Terms of Use (section 15).
- **Each version becomes Apache-2.0** four years after BlueOrbit first publishes it.
- **Models and third-party parts keep their own licences.** Some models do not allow commercial use, or need their
  maker's own licence for a hosted service: Vela shows each model's licence before you download it, and it applies to
  you whatever your licence for Vela. The third-party notices are in `THIRD_PARTY_NOTICES.txt` in Vela's install
  folder, also under **Settings > About** in the dashboard.

The full texts: [Terms of Use](docs/legal/TERMS.txt) and [Privacy Notice](docs/legal/PRIVACY.txt).

## Help

- [User guide](docs/USER_GUIDE.md), with a troubleshooting section, and the [FAQ](docs/FAQ.md).
- News and updates: [@blue0orbit on X](https://x.com/blue0orbit).
- [Release notes](docs/RELEASE_NOTES.md): what changed in each version.
- Questions and commercial licences: the contact address in the Terms of Use (section 15, "Contact").
- A security problem: see [SECURITY.md](SECURITY.md).
- Logs for a report: `%LOCALAPPDATA%\BlueOrbit\logs` (or `C:\ProgramData\BlueOrbit\logs` for an install for all
  users). They never hold your prompts or answers, but an engine's own log may hold parts of them: read them before you
  send them.
