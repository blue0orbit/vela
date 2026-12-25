# Security

## Reporting a security problem

If you find a security problem in BlueOrbit Vela, please tell BlueOrbit privately first: write to the contact address
in the Terms of Use (section 15, "Contact"; the same text is `TERMS.txt` in Vela's install folder, and **Settings >
About > Terms of Use** in the dashboard). Please do not post it publicly until BlueOrbit has had a chance to fix it.

It helps to include:

- the Vela version (**Settings > About** shows it for each PC) and your Windows version;
- what you did, what happened, and what you expected;
- whether it needs a paired PC, the cable, "Share on your network", or an install for all users.

If you attach logs (`%LOCALAPPDATA%\BlueOrbit\logs`, or `C:\ProgramData\BlueOrbit\logs` for an install for all users),
read them first: Vela's own logs never hold prompts, answers or keys, but an engine's own log may hold parts of a
prompt. Never send a key file (anything in the `keys` or `identity` folders of Vela's data folder).

There is no bug bounty. A fix comes in a new release, so keep every PC on the newest one. BlueOrbit cannot contact
you through Vela (it sends nothing home), so it answers by email.

## What Vela listens on by default

Vela uses four ports from a port base: 50054 for an install made with Setup (4780 for the `blueorbit` command started
by hand). "This PC only" means 127.0.0.1, which nothing else on your network can reach.

| Port | What | Where it listens |
|---|---|---|
| base (50054, TCP) | The dashboard and the address for your apps (OpenAI- and Anthropic-style APIs) | This PC only. With **Settings > Network and sharing > Share on your network** on: every address, over plain HTTP (not encrypted), and every request from another device needs an API key. On the main PC, once a PC is paired: also the cable address, for the paired PCs only (their "Open BlueOrbit Vela"), and only while Windows does not treat the cable network as Public |
| base + 1 (50055, UDP) | Discovery announcements, so your PCs find each other | This PC only until the PC is paired or a pairing starts |
| base + 2 (50056, TCP) | The control port: pairing, then the encrypted channel between paired PCs, and the encrypted tunnels for chats and model copies off the cable | This PC only until the PC is paired or a pairing starts |
| base + 3 (50057, TCP) | The bulk port: model copies between your PCs and the cable speed test, each with a one-time ticket | This PC only until the PC is paired or a pairing starts |

A single PC that is never paired therefore listens on 127.0.0.1 only and sends no announcement, and Windows Firewall
asks nothing. When you pair a PC (or start a pairing), the last three open on your networks.

While a model runs, its engine's own server listens on its own port. Vela's requests to it carry a key made for each
install. The two parts of a model split over two PCs talk to each other over the cable on their own ports, with a
secret Vela makes for each run and deletes when the run stops.

## What protects what

- **Pairing** needs the six-digit code shown on the other PC: it works for 5 minutes and for 3 tries, and is never
  written to a log. After pairing, the PCs talk over a mutually authenticated, encrypted channel (Noise XX), and only
  paired PCs that prove their keys are let in.
- **Chats and model copies between PCs**: off the cable (Wi-Fi or Ethernet), each goes through an encrypted tunnel of
  its own between the paired PCs. Over the cable they go directly between your own PCs and Vela does not encrypt them;
  the same holds for the working data a split model's two parts exchange. A PC with an older Vela that cannot make
  tunnels gets the unencrypted route, and Vela says so on its cable screen.
- **Other devices (Share on your network) are not encrypted yet.** A phone, tablet or computer that uses the dashboard
  or the API through **Share on your network** talks to the main PC over plain HTTP: its prompts, the answers and its
  API key cross your Wi-Fi or Ethernet unencrypted, and anyone else who can watch that network could read them. Turn
  it on only on a home network you trust, never on public or shared Wi-Fi, and off when you do not need it (user
  guide, "Chat from a phone or another device on your network").
- **The announcements** are not encrypted or signed. They hold a random-looking identifier (it stays the same), a port
  and a name: the PC's own name only while it is unpaired or showing a pairing code, otherwise "Vela PC" and the first
  four characters of the identifier. Never the PC's hardware.
- **Signing in**: the dashboard on your own PC signs you in with a one-time link from the Start menu or the tray icon.
  Other apps, and other devices when you share on your network, need an API key; one key per app, each revocable in
  **Settings > API keys**.
- **The dashboard** loads nothing from the internet (its fonts and icons are Vela's own) and may only connect back to
  Vela itself. Pictures given as web links are refused, so no engine fetches anything for a request.
- **Releases and updates** are signed: a release's manifest carries an Ed25519 signature checked against BlueOrbit's
  key built into Vela, and every file's SHA-256. Vela installs an update only when you ask: from BlueOrbit's GitHub
  releases (https://github.com/blue0orbit/vela/releases), which it checks once a day unless you turn that off, or from
  a folder or an address on your private network. An unsigned or changed release is never offered.
- **Downloads**: every model file is checked against the SHA-256 that Hugging Face records for it, and every component
  file (engines, the CUDA runtime, Python and its packages) against the SHA-256 the release pins, before it is used. A
  file that does not match is not used.
- **Model content check**: a matching SHA-256 only proves the bytes are the publisher's, not that they are safe. Before
  a model file is used (when it is downloaded, copied from your other PC, or already on the PC when a model starts),
  Vela reads its header: a GGUF whose sizes do not add up, that hides data after or between its weights, or whose chat
  template reaches for the program running it, loads other files, holds a command or a web address, or carries a known
  marker of injected instructions, is refused with one sentence that says why. A refused download or copy is set aside
  (never deleted); a refused file already on the PC stays where it is, and the model is not started. The check reads
  headers only and remembers each file's verdict, so it adds a fraction of a second to a model's first start and almost
  nothing after. It catches the tricks it knows; it is not a virus scanner.
- **llama.cpp**: Vela carries one official llama.cpp build and refuses any older than b8146 (older builds have known
  flaws in how they read GGUF files). If you import models through Ollama yourself, use Ollama 0.17.1 or newer.
- **Rights**: Vela runs with your normal rights and never asks Windows for administrator rights by itself. An install
  for all users adds a Windows task, "BlueOrbit Vela Clocks", that runs as SYSTEM and does one thing: it runs Windows'
  own `nvidia-smi.exe` to lock and reset the graphics card's clocks for the models that use it (no model in this
  version does). Started as
  administrator anyway, Vela refuses to run an engine from a folder that accounts other than administrators can change.
- **The firewall rule** (an install for all users, or the "Allow BlueOrbit Vela to use the cable" button): inbound,
  `blueorbit.exe` only, wired adapters only, the cable's addresses only, on any network category.
- **Keys at rest**: sealed with Windows' data protection (DPAPI, with this PC's key) and limited by Windows' file
  permissions (see "Keys at rest" below).

## Keys at rest

Vela keeps these secrets in its data folder (`%LOCALAPPDATA%\BlueOrbit` for an install for you only,
`%ProgramData%\BlueOrbit` for an install for all users):

| What | Where in the data folder | What someone who copies it could do |
|---|---|---|
| The PC's identity key: its private key for pairing and for the encrypted channel between your PCs | `identity\static.key` | Pose as this PC towards your paired PCs |
| The list of paired PCs, with each one's public key | `trust.json` | Nothing by reading it; a key added to it would let that PC in |
| The API keys you create (in full, so that Vela can check them), the install's own key for **Share on your network**, and the key Vela uses towards its engines | `keys\` | Use your models through Vela's address while it is reachable |
| A running split model's link secret | `run\link` | Nothing after the run: deleted when the run stops |

- **What protects them**: Windows' file permissions, and on Windows, sealing. Each file can be read only by the
  Windows account that runs Vela and by Windows itself (SYSTEM); the identity key's folder drops even the inherited
  Administrators entry (an administrator can still take ownership). The identity key and the keys in `keys\` are also
  sealed with Windows' data protection (DPAPI) using **this PC's key**: a copy of the data folder (a backup, a synced
  folder, the folder taken to another PC or to a new Windows installation) holds no key that works. Vela uses the PC's
  key, not your account's, because its background part (the "Vela Node" task) runs without your password, and your
  account's key cannot be used there.
- **What sealing does not stop**: a program running on this PC under your account, or as an administrator, can still
  open them the way Vela does; so can someone who has the whole disk together with Windows' own secrets. Not sealed:
  the sign-in secret of the running Vela (`run\`, made new at every start and removed when Vela stops), a running split
  model's link secret and the settings the engines read themselves while a model runs (`run\link\`, `serve\`), a key
  file you imported for an engine that reads it itself (`keys\store\*_KEY_FILE`), and `trust.json` (it holds public
  keys only).
- **A key that cannot be opened here** (the data folder came from another PC or Windows installation) is set aside
  beside it (`<name>.unreadable-<time>`, never deleted) and Vela makes a new one, so it always starts: pair your PCs
  again and make new API keys. You can always sign in from the Start menu or the tray icon.
- **Keys from an older Vela** are sealed in place the first time this one reads them. To keep keys unsealed, or to go
  back to a Vela from before sealing (it cannot read sealed keys), start Vela once with the environment variable
  `BLUEORBIT_KEYS_PLAIN=1`: it writes them back unsealed.
- **What to do**: turn on **BitLocker** (or Windows' **device encryption**) for the drive that holds the data folder;
  keep backups of that folder as private as the PC itself; and if you think an API key was seen by someone else,
  revoke it in **Settings > API keys**.
- A browser signed in with a key (on a phone or another computer) keeps that key in its own storage until you choose
  **Settings > This browser > Sign out and forget the key** there. Your chats are kept by your browser too, not by
  Vela, and saved long conversations (if you turn that on) are on the PC's disk; none of them is encrypted by Vela.

## Known limits

- Setup and `blueorbit.exe` are not signed with a code-signing (Authenticode) certificate: Vela is free, and BlueOrbit
  does not buy one. Windows shows "Unknown publisher" (and SmartScreen may say "Windows protected your PC"). Releases
  are signed with BlueOrbit's own Ed25519 key instead, and each release page lists every file's SHA-256: check a
  download's SHA-256 (`Get-FileHash <file> -Algorithm SHA256`, against the release page or its `SHA256SUMS.txt`) before
  you run it. Vela's own update check and "Update now" use only a release whose
  signature checks out.
- Announcements are unauthenticated and their identifier is stable. A network that uses the same address range as one
  your main PC uses (many home routers share ranges) may receive a paired PC's announcements, with the identifier and
  "Vela PC" only.
- The engines come from other open-source projects. BlueOrbit has not yet reviewed every engine's own code for network
  use.
- The details of what Vela keeps and sends are in the Privacy Notice ([docs/legal/PRIVACY.txt](docs/legal/PRIVACY.txt)).
