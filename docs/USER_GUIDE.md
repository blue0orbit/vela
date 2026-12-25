# BlueOrbit Vela user guide

BlueOrbit Vela runs large AI language models on your own PCs. One PC on its own works, and several of your PCs can
work together: each runs its own model, or a copy of one, and GLM-5.3-Flash can be split over two PCs joined by a
Thunderbolt or USB4 cable: Vela plans the split for your two PCs each time it starts (see "Where it runs").

This guide is for the current version of BlueOrbit Vela. **Settings**, **About** shows the version on each of your
PCs. Install the same version on every PC you use together (see "Updates"). What a PC needs (Windows, memory, disk,
graphics) is in `REQUIREMENTS.md`; short answers to common questions are in `FAQ.md`.

In this guide:
- the **main PC** runs **BlueOrbit Vela** and shows the dashboard in your browser.
- the **second PC** runs **BlueOrbit Vela Node** and runs models for the main PC.

Vela works with up to 8 PCs: the main PC and up to 7 more. They join over your Wi-Fi or Ethernet and need no cable.
Each runs one-PC models, copies of a model, and Mixed (see "A third PC, and more").

You never make a folder, set a workspace, or choose to run Vela as administrator. Vela finds what it needs on each PC
by itself.

The dashboard shows each PC by its own Windows name (as in **Settings → System → About** on that PC). The PC names in
this guide (OFFICE-PC, DESK) are examples.

Everything stays on your own PCs. Vela uses the internet for two things only: what a model you choose needs (its
files, and the components it needs on this PC, from their official sources), and a check on GitHub once a day for a
newer version of Vela (it sends nothing about you; **Check for updates** in **Settings**, **Updates** turns it off).
Once a model and its components are on your PC, it runs without the internet. Vela sends nothing at all to BlueOrbit
(see "Terms of Use and privacy").

## 1. Install

### The quick way: double-click, accept the terms, it opens

On a new PC (your only PC, or your main PC), use Setup, `BlueOrbitVela-Setup-<version>.exe`, for any PC: an NVIDIA,
AMD or Intel graphics card, or none. Setup installs the Vela app only. What a model needs to run on this PC (its
engine, a runtime: the **components**) comes later, only when you choose a model that needs it, so nothing this PC
never uses lands on its disk (see "Components" below).

1. Double-click it. Windows may say "Windows protected your PC" or "Unknown publisher": Vela is free and Setup is not
   signed with a paid code-signing certificate (its releases are signed with BlueOrbit's own key instead). Click
   **More info**, then **Run anyway**, only for a file you got from https://github.com/blue0orbit/vela/releases and
   checked: in PowerShell, `Get-FileHash <the file> -Algorithm SHA256` must print the SHA-256 the release page (and its
   `SHA256SUMS.txt`) lists for it.
2. Read the **BlueOrbit Vela Terms of Use**, choose **I accept the agreement**, and click **Next**.
3. Keep the answers Setup suggests (for you only, with no administrator prompt; its own folder; this is the main PC)
   and click **Install**. The last page has **Open BlueOrbit Vela** ticked: click **Finish**.

BlueOrbit Vela opens in your browser, signed in, on one screen. It says what runs models on this PC, for example "This
PC runs models with llama.cpp on its AMD Radeon RX 7600 (Vulkan).", and offers the model that suits this PC's memory:

1. Click **Get <model>**. Its licence shows: read it, then click **Accept the licence and download**.
2. One line shows the download (about 12 to 24 GB, so it can take a while; you can close the page, it goes on), then the
   check of every file. The first time, the same line also fetches the components this model needs on this PC, with
   their size in MB, each from its official source. Nothing else to do.
3. Click **Start**. The model starts on this PC and **Chat** opens.

If no model fits this PC's memory yet (the smallest needs about 16 GB of memory), the screen says so. **Skip: I will
pick later** opens Models instead. **Two PCs? Set them up step by step** goes through the steps below in the dashboard.

### What the GitHub release holds

BlueOrbit's release page, https://github.com/blue0orbit/vela/releases/latest, holds `BlueOrbitVela-Setup-<version>.exe`,
`SHA256SUMS.txt` (the SHA-256 of every file on the page), two small files Vela's update check reads
(`release-manifest.json` and its signature), and the Terms of Use and Privacy Notice (`TERMS.txt`, `PRIVACY.txt`; from
releases after 0.0.43). That Setup is all you need on every PC. Vela can also install from a full
release folder (with `blueorbit install`, which checks BlueOrbit's signature and every file first, see
`AGENT_INSTALL.md`) or take its components from an offline package (`blueorbit install --components <the folder>`);
neither is on the GitHub release in this version.

From PowerShell instead of a double-click: `AGENT_INSTALL.md` (step 1) has the commands that download the Setup from
the release page, check BlueOrbit's signature on `release-manifest.json` with Windows' own `ssh-keygen` and the
Setup's SHA-256 against it, and then run it silently. On a PC that already has a `blueorbit.exe` outside the folder it
installs into, `blueorbit install --github --role main --yes` does the same checks itself (`--yes` means you accept the
Terms of Use, see "Terms of Use and privacy"). Later versions: `blueorbit update` (see "Updates").

### Step by step (a second PC, updates, all users)

Do this on each PC you use. Install the same version on every PC you pair (see "Updates").

1. Download `BlueOrbitVela-Setup-<version>.exe` from the release page on each PC (or copy it from one PC to the
   others), and check its SHA-256 as above.
2. Double-click the installer.
   Windows may say "Windows protected your PC", because the file is not signed with a code-signing certificate
   (BlueOrbit signs its releases with its own key). Click **More info**, then **Run anyway**. Only do this for a file
   you checked.
3. Setup asks how to install:
   - **Install for me only (recommended)**: you do not need to be an administrator. Everything works.
   - **Install for all users**: it goes to Program Files, which only administrators can change. Setup then also adds a
     small Windows task, "BlueOrbit Vela Clocks". It can lock the graphics card's speed (its clocks) while a model that
     uses the lock runs; no model in this version does. It runs in the background with no window. Vela itself
     still runs with normal rights (see "Troubleshooting", "GPU clocks not locked"). Windows asks "Do you want to
     allow this app to make changes to your device?": click **Yes**. If Windows asks for a password instead, your
     account is not an administrator: cancel, and install for you only.
4. Setup shows the **BlueOrbit Vela Terms of Use**. Read them (the Privacy Notice is installed beside them, see "Terms
   of Use and privacy"), choose **I accept the agreement** and click **Next**. Without that, Setup does not install.
   Vela is free for personal, academic and evaluation use, and for business use under USD 1,000,000 of Total
   Finances; larger organisations and hosted services need a commercial licence (Terms of Use, section 3).
5. Keep the folder it offers: `%LOCALAPPDATA%\Programs\BlueOrbit` (for you only) or `C:\Program Files\BlueOrbit` (for
   all users). For all users, a folder you pick yourself may be one that other accounts can change. Setup then says
   "<folder> can be changed by accounts that are not administrators, so Vela will run its models there with the GPU
   clocks unlocked, which may be a little slower."
6. Setup asks **Is this your main PC or the second PC?**
   - **This is my main PC**: the one you use. It opens the dashboard and starts the models. Pick it for the PC with
     the larger graphics card. Pick it too if you have only one PC.
   - **This is the second PC**: it runs models for the main PC. You pair it once with a code it shows, and then leave
     it running. Pick it also on a third PC, and on every PC after it.
7. The next page has boxes. Each one says what it does, and you only see the ones for this PC:
   - Main PC: **Start BlueOrbit Vela when I sign in to Windows** (empty at first). Tick it if you want BlueOrbit Vela
     to start by itself every time you sign in. It then waits in the notification area (by the clock) and opens no
     browser. You can change this later in **Settings** or with the icon (see "The icon").
   - Second PC: **Start BlueOrbit Vela Node with Windows** (ticked). Leave it ticked, so the main PC can always reach
     this PC. Installed for all users, the node then runs in the background from the moment Windows starts, also when
     nobody is signed in and when the laptop's screen goes off.
   - Only for all users: **Let your two PCs reach each other over the cable through Windows Firewall** (ticked; it
     matters only if you join two PCs with a cable).
     Leave it ticked: Windows then lets the other PC in over the cable without asking, whether Windows calls the cable
     network Public or Private. It lets in only BlueOrbit Vela, only over a wired connection (never Wi-Fi), only from
     the cable's addresses, and Vela still talks only to the PC you pair.
   - **Also mark the cable network between your PCs as Private** (not ticked). Not needed: leave it. For a "for me
     only" install, Vela itself offers its one button for the firewall once the cable is in (section 3).
8. Click **Install**, then **Finish**. The last page says what to do next on this PC.

**Components.** Setup installs the app only. The engines (the programs that run the models) and what they need are
components, and each PC gets only the ones its own models need, when you choose such a model. Vela then shows one
line with what this PC still needs for that model and its size in MB, and fetches it from the official sources:
NVIDIA's CUDA runtime from NVIDIA, llama.cpp and Strata from their official GitHub releases, Python from python.org
and its packages from PyPI, and BlueOrbit Vela's own engines from BlueOrbit's components release on GitHub (or an
offline package, or your update source: see "Updates"). Every file is checked against the SHA-256 written into Vela for
it before it is used; a download that breaks off goes on where it stopped, and one that fails three times says why in
one sentence. The Privacy Notice lists every address (see "Terms of Use and privacy"). **Settings**, **Components**
lists what is installed (see "Settings").

**A PC without a recent NVIDIA card runs models too.** Vela's own engines need an NVIDIA RTX 20 series card or newer
with driver 580 or newer; the GLM engine (GLM-5.3-Flash) needs an
RTX 40 or 50 series card. Any other PC (an older NVIDIA driver or card, AMD or Intel graphics, or no graphics card at
all) gets llama.cpp instead, as a component from its official release, and Vela picks it by itself:

| This PC has | It runs models with |
|---|---|
| an NVIDIA RTX 20 series card or newer, driver 580 or newer | BlueOrbit Vela's own engines, for the models they run (the GLM engine on RTX 40 and 50 series cards only); llama.cpp for the others, NemoChonk-Nano-95B-A7B included in this version |
| an NVIDIA card with an older driver, or an older NVIDIA card (GTX 900 series and newer); CUDA 12 needs driver 528 or newer on RTX 30 and 40 cards, 551 or newer on the others | llama.cpp, CUDA 12 build |
| AMD or Intel graphics (Radeon, Arc, Iris Xe), or an NVIDIA card CUDA 12 cannot run | llama.cpp, Vulkan build |
| no graphics llama.cpp can use (or only older Intel UHD graphics) | llama.cpp on the processor |

So far BlueOrbit has run Vela on PCs with NVIDIA RTX 40 and 50 series cards; the llama.cpp presets for the other kinds
of PC are covered by tests but have not run on such a PC yet. A model BlueOrbit has not run carries an **Untested**
chip (see "Which presets have run").

The first-run page says which in one sentence, for example "This PC runs models with llama.cpp on its Intel graphics
(Vulkan)." Such a PC is offered the smaller models llama.cpp runs: Inkling-2-Mini first (UD-Q4_K_XL with about 20 GB
to give it, the smaller IQ3_S on a 16 GB PC), and Ornith-1.5-35B-A3B and Qwen3.6-35B-A3B with 32 GB or more. Vela sets
the context from the PC's memory and lets llama.cpp put as much of the model on the graphics card as fits. With 8 GB
of memory or less no model in the catalogue fits yet, and the page says so. They answer in Vela's own Chat and at your
address, like any other model. A model too big for the PC is not started, and Start says so in one sentence, for
example "Qwen3.6-35B-A3B UD-Q4_K_XL needs about 23.9 GB of memory and DESK has 13.1 GB, so it was not started
there." The second figure is what a model may use there: the PC's memory less about 3.8 GB that Windows keeps, plus
its graphics card's own memory less about 1 GB. Nothing starts and nothing changes on that PC. (These figures come
from Vela's fit rule, not from a measurement on your PC: see `REQUIREMENTS.md`.)

An update installs the same way: it remembers your choices, also which PC this is. To switch between "for me only"
and "for all users", uninstall first (you can keep your data, see "Uninstall").

You now have these Start-menu entries:
- On the main PC: **BlueOrbit Vela** starts BlueOrbit Vela and opens the dashboard, already signed in. It opens no
  window of its own: it shows a small icon in the notification area, by the clock. **Stop BlueOrbit Vela** stops it.
- On the second PC: **BlueOrbit Vela Node** starts this PC as the second PC and opens its page with the pairing code.
  It also has an icon by the clock.
- On both: **BlueOrbit Vela Terms of Use** and **BlueOrbit Vela Privacy Notice** open those texts.

Want an AI agent (or a script) to install, check and pair Vela with commands? `AGENT_INSTALL.md` in the install folder
(beside `blueorbit.exe`) has every step.

## 2. The first start

### The Windows Firewall question

On a single PC, Windows asks nothing: until you pair it with another PC, BlueOrbit Vela listens only on the PC itself.
When you pair a PC (the second PC's code page, or **Add a PC** on the main PC), Windows Firewall may ask once whether to
allow "blueorbit".

- Tick **Private networks**. Leave **Public networks** empty.
- Click **Allow**.

This happens once on each PC. If Setup added Vela's firewall rule (for all users), Windows may not ask at all.
On the second PC (and on any further PC), Windows may also ask once for a model's own engine program, the first time a
model runs there. Answer the same way: Private networks only.

If you clicked **Cancel** by mistake, the two PCs cannot find each other. To fix it:
1. Open **Windows Security**, then **Firewall & network protection**, then **Allow an app through firewall**.
2. Click **Change settings**, find **blueorbit**, and tick **Private**.

### Signed in by itself

On the main PC, the dashboard signs you in by itself when you open it from the Start menu or from the icon by the
clock. You never paste a key on this PC. The first page says "You are signed in on" your PC's name, and "No key is
needed on this PC". Keys are only for your other apps (see "Connect other apps").

### The setup steps

A fresh install opens on a short setup: **Welcome**, **This PC**, **Cable**, **Pair**, **First model**. Click
**Get started**. **Skip setup** goes straight to the dashboard. No step asks you for a folder or a workspace.

On **Which PC is this?** pick one, then **Continue**:
- **Main PC**: runs the dashboard and gives your apps their address. Pick this on the PC you work on.
- **Second PC**: runs models for the main PC. It shows a pairing code, then runs in the background.
- **Just this PC**: you have one PC (an external graphics card counts as one more graphics card of it: see
  **Graphics card** in "A model's own settings"). It runs every model that fits it. Vela skips the cable and the
  pairing, and goes straight to your first model. **Add a PC** on **Devices** pairs a second PC later.

One choice may say "Suggested", with the reason (for example the PC with the larger graphics card).

Picked **Second PC** on the PC you meant as the main PC, or the other way round? Choosing the other answer here
switches the install: the page says **This PC becomes the second PC**, BlueOrbit Vela starts again as the second PC,
and its page opens in a new tab with the code. If nothing happens after a minute and a half, the page says what to do
by hand: stop BlueOrbit Vela from its icon (**Stop BlueOrbit Vela**), then start **BlueOrbit Vela Node** from the
Start menu.

The last step, **Pick your first model**, shows the models that can start now, with their speed where one is known.
Click one to start it. It answers in **Chat** and at your address. **Skip: I will pick later** opens the dashboard.

When this PC does not have the components its first model needs yet, this step (and the second PC's page) shows one
line about them first, with their size in MB. Click **Get the engines**: a line follows the download (for example
"412 of 1530 MB", with the component it is on) and goes away when they are in. They come from their official sources,
as "Components" in "Install" says. Vela's own engines need an NVIDIA RTX 20 series card or newer (the GLM engine an
RTX 40 or 50 series card) and driver 580 or newer; with an older driver this PC runs llama.cpp instead (the line says
so), and a newer driver from Windows Update or nvidia.com brings Vela's own engines back. On a PC without a recent
NVIDIA card the line says what runs models here, and the model it suggests comes first.

## 3. The cable between your PCs

A Thunderbolt 4 or USB4 cable between the main PC and the second PC makes model copies between them faster, and lets
the second PC open the main PC's dashboard. Splitting one model across the two PCs needs it too (GLM-5.3-Flash in this
version). Everything else works without it (see "Without a cable" below).

### Connect your two PCs with a cable

On the main PC, after **Which PC is this?**, setup shows **Connect your two PCs with a cable**. Plug the cable into
both PCs, in the ports marked with the lightning symbol. You type nothing: the page follows the cable by itself.

What the page can say:
- **Waiting for the cable…**: no cable is in yet, or the PC has no Thunderbolt or USB4 network yet.
- **Connecting…**: the cable is in, and Windows is still giving it an address. This takes a few seconds.
- **The cable is in, but this PC has no network on it.**: Thunderbolt or USB4 networking is off or missing on this
  PC. The page says what to turn on or install.
- **The cable is in, but Windows gave the cable no address.**
- **Windows blocks the cable on this PC.**
- **The cable is up; waiting for the other PC.**: start BlueOrbit Vela on the other PC.
- **The other PC blocks the cable.**: fix it on the other PC. Its own page has the same button.
- **Connected, but slow**: the speed it found, and what split models need: at least 5 Gbit/s and at most 0.5 ms. A
  cable under 10 Gbit/s still runs them (the sentence says it is slower than the cables Vela's split plans were
  measured on); right after pairing Vela measures the cable by itself, and a split model started meanwhile waits for it.
- **Connected**, with the speed and both PCs by their own names: "Split models are ready". Click **Next: pair your
  second PC**.

Under the headline, one sentence says why, and one says what to do.

### The one button: Allow BlueOrbit Vela to use the cable

Windows Firewall lets the other PC in over the cable only with Vela's firewall rule. Setup adds it for you in an
install "for all users" (its firewall box, ticked). In an install "for me only", or if the box was not ticked, the
rule is missing, and Vela offers the fix. The button shows **only while the rule is missing** on this PC (or when
Windows gave the cable no address, below). Then the page says:
- **Windows blocks the cable on this PC.**
- "Windows Firewall on <this PC> does not let BlueOrbit Vela take connections over the cable (...)." (When Windows
  calls the cable network Public, the sentence says so too.)
- "Click "Allow BlueOrbit Vela to use the cable" and approve the one Windows prompt: it lets Vela through Windows
  Firewall on wired adapters, on any network category, on the cable only."

Under it is one button, **Allow BlueOrbit Vela to use the cable**, with the note "Windows asks you once for permission
(an administrator prompt). Vela then adds its firewall rules for the cable (Vela and the engines of the models it splits
over two PCs; wired, the cable's addresses only); nothing else changes."
1. Click the button. It says **Waiting for Windows…** while Windows asks.
2. Windows asks "Do you want to allow this app to make changes to your device?". Click **Yes**.
3. That is all. Windows now lets Vela in over the cable, whether it calls the cable network Public or Private (Windows
   often marks it Public again later; that no longer matters). The page looks again by itself and moves on, to
   **Connected** once the other PC answers.

When Windows gave the cable no address at all, the page says "The cable is connected, but Windows gave "<adapter>" on
<this PC> no address." The same button then also gives the cable a fixed address.

- If you answered **No**, the page says "Windows was answered no. Click the button again to allow it."
- The button shows only when it is needed, and only once for a cable network. It needs a copy installed with Setup.
  If Windows still blocks the cable after it, the page shows the steps by hand (see "Troubleshooting", "The PCs cannot
  see each other").

When the other PC is the one whose rule is missing, this PC's page says **The other PC blocks the cable.** and "On
<other PC>, open BlueOrbit Vela and click "Allow BlueOrbit Vela to use the cable" (one Windows prompt there)." On the
second PC, start **BlueOrbit Vela Node** from the Start menu: its page shows its own side of the cable, with the same
button.

**Skip, I'll use Wi-Fi** (or **Skip, I have no cable** when there is no cable at all) goes on to pairing.

### Plugged in later? Nothing to type

Vela looks at the network adapters every few seconds. A cable plugged in after the install, or plugged in again, is
found by itself, with the address Windows gives it (often 169.254.x.x). **Devices** shows the same live panel, **The
cable between your PCs**, with the same button when it is needed. With one PC and no cable, Devices does not show
the panel.

### Without a cable

Without the cable, everything works over Wi-Fi or your home network (only a split model needs the cable):
- pairing;
- one-PC models on either PC, also on the second PC;
- two copies, and Mixed (a different model on each PC);
- copying models from one PC to the other.

Some things to know:
- Both PCs must be on the same network, with ordinary (IPv4) addresses. If the main PC reaches the second PC only over
  IPv6, a model on the second PC cannot start, and the message says to put both PCs on the same Wi-Fi or Ethernet
  network, or to connect the cable.
- Over Wi-Fi or Ethernet, chats with models on the other PC and model copies to it are encrypted: each goes through an
  encrypted connection of its own between your two paired PCs, so someone who can read your network's traffic cannot
  read them. (Over the cable they go directly between your own PCs.) If the other PC still runs an older Vela, they
  are not encrypted, and the cable panel says so in one line ("Over Wi-Fi, chats with models on <PC> are not
  encrypted yet. Update BlueOrbit Vela on <PC> to encrypt them."); update Vela there to fix it.
- **Open BlueOrbit Vela** on the second PC (see "Pair the second PC") works over the cable only.

### A third PC, and more

A Thunderbolt or USB4 cable joins exactly two PCs, so the cable stays between the main PC and the second PC. Every PC
after them joins over your Wi-Fi or Ethernet. That is normal, not a fault: there is nothing to plug in or fix, and Vela
changes nothing in Windows for it.

Once such a PC is paired, the cable panel lists it with one sentence: "<PC> joins over your network: one-PC models,
copies and Mixed run there; splits use <main PC> and <second PC>." Chats with its models and copies to it are encrypted
on the way; only a PC that still runs an older Vela gets one more line: "Over Wi-Fi, chats with models on <PC> are not
encrypted yet." The panel then names the two cabled PCs instead of "both PCs", for example "Split models are ready:
the big models run on <main PC> and <second PC> over the cable." On **Devices**, the picture shows that PC **On your
network**.

## 4. Pair the second PC

You do this once. The PCs remember each other after that. The code always comes from the second PC; the main PC shows
no code of its own.

1. **On the second PC**, start **BlueOrbit Vela Node** from the Start menu.
   Your browser opens its page, **This PC joins your main PC**. It shows a six-digit pairing code, how long it works
   ("Works for 5:00") and how many tries are left. Leave the page open.
2. **On the main PC**, open **Devices**, then **Add a PC**. On a fresh install, setup's **Pair your second PC** step
   is the same screen. It has three steps:
   1. **On the other PC, open BlueOrbit Vela and choose Second PC.** You did that in step 1.
   2. **Type its code here.** The second PC shows up by its name, with an ID and how it was heard (for example the
      cable). If several PCs show up, click the one whose window shows the code. Check that the ID matches the one on
      that PC. Type the code and click **Pair**.
   3. **Link test.** Vela measures the cable and the Wi-Fi, and checks that data arrives intact both ways. **Test the
      link** runs it again. **Pick a model** goes on.
3. The second PC's page now says **Paired with** the main PC's name. You can close it. BlueOrbit Vela keeps running in
   the background there; its icon by the clock shows it is on.

A wrong code says how many tries are left (3 tries from the main PC). A code lasts 5 minutes. When the tries or the
time run out, click **Show a code** on the second PC's page for a new one. **New code** gives a new one at any time.
The code only works on your own network. It is never written to a log file.

**Using the second PC itself.** Once paired and connected over the cable, the second PC's page has **Open BlueOrbit
Vela**. It opens the main PC's dashboard on the second PC: Chat, Models, Monitor and the rest, as on the main PC.
Two things stay on the main PC itself: pairing, and choosing which PC is the main PC.

**Unpair.** On **Devices**, each paired PC has **Unpair…**. It asks first: the PC loses access at once, and models
that need it cannot run until you pair it again with a new code.

**More PCs.** Install the same version of Vela on the new PC and pick **This is the second PC** in Setup. Then pair it
the same way: start **BlueOrbit Vela Node** on it and type its code under **Add a PC**. It joins over your Wi-Fi or
Ethernet; it needs no cable. It runs the second PC's one-PC models, one at a time. It can also run a copy of a model
that already runs elsewhere, or its own model in Mixed. Chats with models on that PC and copies to it are encrypted
over your network (if it runs an older Vela they are not, and the cable panel says so). Split models stay on the main
and the second PC, which the cable joins (see "A third PC, and more"). Vela takes up to 8 PCs; to pair a ninth, unpair
one first.

**What the PCs announce.** So that they find each other, the PCs send a small announcement on the cable, on your
networks while a pairing code is shown, and from the second PC on the networks its main PC is on. It never says your
PC's hardware, and once a PC is paired it says "Vela PC" and a short id instead of the PC's name. While a PC is not
paired and no pairing is under way, it sends none and listens only on itself.

## 5. Models

Open **Models**. It has two tabs:
- **On your PCs**: the models whose files are ready on a PC, or on their way to one. A column for each PC says what
  is there.
- **Get more models**: every other model in Vela's catalogue, in families (Qwen3.8, Qwen 4, GLM, NemoChonk, ...),
  folded until you open one. A model BlueOrbit has not run on its own PCs yet carries an **Untested** chip: "Not yet
  verified on our test PCs. It should work; please report problems."

The search box finds a model by its name, quant or publisher, in both tabs.

### Get a model: download it, or read it in place

- **Download…** (on the main PC) asks first. It shows the size, where the files come from, the licence and the model
  card. **Accept the licence and download** starts it. Every file is checked against the SHA-256 that Hugging Face
  records for it, and a file that does not match is not used. The model then shows under **On your PCs** with its
  progress.
- **Runs in Vela** means Vela has a preset to start the model once its files are there. **Download only** means Vela
  has no preset or engine for it yet: you can download it, not run it.
- **Components.** When a model needs a component this PC does not have yet (its engine, the CUDA runtime, Python),
  the download asks for it in the same step: one line says what is still needed and how many MB, from the official
  sources (see "Components" in "Install"). Every file is checked before it is used. With the offline package
  installed, or the components already there, nothing more is fetched.
- Some models need a few more files made after the download. The row then says **Downloaded**, "Still to make on this
  PC", and offers **Prepare**. Vela makes them with the engine's own tools, at low priority (**Preparing…**). Then the
  row says **Ready**.
- **Copy to** and the other PC's name sends a model from the main PC to the other PC. It is in that PC's row under
  **Files on each PC**. A bar shows the progress. The copy is checked at both ends, so a damaged file is never used.
  Files that are already there are skipped. The other PC keeps the model in its own models folder, as if it had been
  downloaded there.
  - The copy reads the model where the main PC has it: in Vela's own models folder, or in the folder where it already
    had the files (below). It only reads that folder: nothing there is changed, moved or deleted. It sends only the
    model's own files, and the files Prepare made.
  - When the copy cannot start yet, **Copy to** is greyed out with the reason under it:
    - **After Prepare finishes on** the main PC: the model still needs files made there (NemoChonk MXFP4's
      tokenizer, say). The other PC does not make them itself, so the copy takes them. Press **Prepare** on the main
      PC's row first.
    - **After the download finishes on** the main PC.
    - The other PC does not have enough free space for its models (it keeps 1 GB free), or a file of the model is not
      on the main PC: the sentence says which.
  - When the other PC is offline, its row says so; **Copy to** shows when it connects.
- **Files already on this PC.** When you already have a model's files from Strata (another program that runs these
  models), Vela uses them where they are and does not change them. The row says **Ready** and "Uses the model files
  already on this PC (from Strata), no download", with the folder. No download is needed. **Copy to** sends them to the
  other PC as above.

### Add a model from this PC

**Add a model from this PC…** on **Models** runs a model file you already have. Type (or paste) the full path of a
`.gguf` file on the main PC, any part of a model split into parts, or the folder that holds it, and click **Add**. Vela
reads it where it is (nothing is copied or downloaded), checks it like a download, and says in one sentence what it
added and how it runs, or why no engine reads it. An added model shows "Added from <path>" and runs on llama.cpp; when
one of Vela's own engines can read it too, **Prepare for Vela's fast engines** (with its size and time) makes what
that engine needs beside it, and the row then says "Ready on Vela's engine.". **Remove** takes it out of Vela (it asks
first) and never deletes its files.

### Windows Defender and the models folder

Windows Defender checks every model file as Vela reads it, which can make a model load much slower. So Vela offers to
let Windows Defender skip its models folder. It never does this by itself: you click, and Windows asks you first.
- At your first model download or **Add a model from this PC**, Vela asks once: "Models load faster if Windows
  Defender skips Vela's models folder, where Vela checks every downloaded file itself." **Let Windows Defender skip it
  (Windows will ask)** opens one Windows prompt; click **Yes**. **No thanks** asks nothing and turns the setting off;
  Vela does not ask again by itself.
- Only Vela's own models folder by default. A folder you add for models (**Add a model from this PC**, or a folder of
  model files Vela looks in) and a models folder you move (**Move models…**) each get their own question: "Windows
  Defender won't scan files placed in this folder." A move takes the old folder's exclusion away in the same step.
- Vela never asks Windows Defender to skip a whole drive, your user folder, Windows, Program Files, your Downloads or
  a temporary folder, its own program and engine folders, its data folder or another folder in it (its keys, logs and
  settings stay scanned), or a network folder.
- Vela makes the change itself, through Windows Defender's own settings (no script), and writes down which folders it
  added (defender-exclusions.json in its data folder). Setup changes nothing in Windows Defender.
- If Windows refuses (Tamper Protection, your organisation's settings, another antivirus, or **No** at Windows'
  prompt), **Settings**, **Windows Defender** says so in one line. Models still work; they may load a little slower.
- **Settings**, **Windows Defender**, **Let Windows Defender skip model folders (faster loading)** (on by default):
  turning it off takes away every folder Vela added (one Windows prompt). The uninstaller removes them too.

### Which presets have run

A **preset** is one way to start a model: an engine, its settings, one PC or two. Vela's catalogue has many presets,
and only some have been run so far. Beside each preset, Vela shows:

- its engine's name (for example `strata-inkling` or llama.cpp's);
- **Ran on this PC** and the date, once it has answered on this PC (point at it for how many requests);
- **Not tried here yet: its first start is its first try**, for a preset that has not run on BlueOrbit's PCs or yours.

A model that BlueOrbit has not run on its own test PCs carries an **Untested** chip. It should work: if it does not
(or if it does), **Share this result** on the Monitor gives you the exact text to send (see "The other screens").

### Fast or Accurate?

Pick a model, then its quality tier. Each tier is a card with the speed of your own runs of it on this PC, or "Not
measured on this PC yet":

- **Fast: tuned for speed; answers can differ slightly from the original model.** Most Qwen3.8-Flash-Next models
  have it, as their default.
- **Accurate: closest to the original model, slower.** Use it when the answer must be just right. It is one click
  away.

How much faster Fast is depends on the model and your PC: run both, and each card shows your own speed.

The default tier has a small **default** tag. A tier you picked yourself is kept: the last placement and tier you
started wins over the default.

Some models have only one tier (Accurate). **Models** then shows that tier without a switch, and one line says why it
is the default.

Each model also shows a quality line. It gives the measured numbers when there are some. When nobody has measured
it, it says "Quality against Q8 not measured here".

### Where it runs

Click a model in the table. The panel beside it (under it on a phone) shows, from the top: the model's name, its
quality, one line about its licence, **Where it runs**, **Files on each PC**, the tier, the engine, your own speed,
the checks, and at the bottom the **Start bar**.

**The licence line.** One small grey line gives the licence's name (for example "Mistral 5 Ecosystem Open-Weight
License · not open source"). **Details** opens the whole note from the catalogue, **Read the licence**, **Model card**
and, for a model that runs on an engine made by someone else, that engine's credit (for example "Mistral 5 Nano engine
by Peasant Smith / Project Maya"). The same credit also shows beside the engine. A model whose makers removed or
weakened its safety filters (an "abliterated" or "derisked" model) has the line in orange instead, with the warning
first; read its Details before you use it.

**Where it runs** has a card for each choice. Each card has a small picture: each PC as a screen in its own colour, the
model as its layers in amber, a PC left free drawn dashed. The cards come in two groups:

- **One PC**: a card for each PC, by its own name (for example **OFFICE-PC**). The whole model runs on that PC. The
  other PC stays free for another model. With more than four PCs, the PCs are a list.
- **Both PCs** (**Several PCs** with three or more):
  - **Split**: one model divided across both PCs. Each PC holds part of its layers, and both work on every answer,
    over the cable: the main PC runs the first layers and answers your apps, the second PC the rest. It is for models
    too big for one PC. In this version GLM-5.3-Flash has a split, for any two PCs whose graphics cards Vela's own
    engines run (NVIDIA RTX 20 series or newer). Each time it starts, Vela plans it for your two PCs: where the model
    is cut and which graphics card each PC uses (a PC with an eGPU may use it), from each PC's cards, memory and
    processor and the cable's measured speed, keeping the room your settings leave free on each card and in memory.
    Each card also needs room beside its part for the buffers it reads prompts with (about 2.2 GB for 8,192-token
    chunks): on a smaller card, such as an 8 GB one that keeps 1,024 MiB free for its screen, Vela gives that PC fewer
    layers so the room is there, and reads prompts in smaller chunks where the room would cost answer speed, and says
    so; a card too small for them at any split point is refused before anything starts, with the one-PC option.
    The start says what it planned. When the two PCs cannot hold all of the model's experts in graphics memory and
    memory together, the rest would be read from the disk for every token. Vela then compares that with each PC alone:
    if the split is still expected to be faster, it starts split and says so, with the numbers. If one PC alone is
    expected to be faster, it says to start the model there, and starts nothing. A split runs only over the cable that
    joins the two PCs directly: over your home network or Wi-Fi the two parts would talk unencrypted, so Vela offers a
    copy on each PC instead. Both PCs need the model's files (download it on each PC, or use **Copy to**). It shows
    **Untested** until it has run on your PCs. (A split needs nothing more from you: for each run, Vela makes a new
    secret that lets the two parts of the model know each other, sends it over the paired PCs' encrypted connection,
    and deletes it when the run stops. Both PCs must run the same version.)
  - **Two copies**: a full copy on each PC. Each request goes to the copy that will finish it first, so more answers
    run at the same time; each answer uses one PC. This helps when apps send 3 or more requests at once. A single
    chat is fastest on the PC with the faster graphics card. Both copies use the same tier. With three or more PCs it
    is called **Copies**, with a tick for each PC that runs one.
  - **Mixed**: a different model on each PC. Each PC's list shows only the models whose files are ready on it, with a
    search when there are more than 8; **Get more models…** at its foot opens the catalogue. With three or more PCs,
    Mixed has a row **Split over** the two cabled PCs, then a row for each PC.

One line under **Both PCs** tells Split from Two copies, and **Split or Two copies: what is the difference?** opens a
short side-by-side comparison.

**Recommended** marks the choice Vela picks when you have not picked one: the one you started last, else the first
that can start. It shows only while that choice can start now, and it does not move when you pick another. It says
nothing about speed.

A card that cannot be picked now stays in its place, greyed, with its reason in one line: "Not offered on this PC
yet", the size ("Needs 94 GB; OFFICE-PC has 80 GB", or "Fits the two PCs (58 GB of 203 GB); not offered for this model
yet"), "GAMING-LAPTOP is offline." Click it to see what that choice means and why it cannot run; it does not change
your pick. A choice that can run but where a check fails right now (for example the model is not on that PC yet) can
still be picked: the checks below then say what is missing.

Under the cards, a box says in one sentence what the choice you picked means.

**Files on each PC** comes right under the cards: a row for each PC with what it holds and its action (**Prepare**,
**Copy to**, **Download…**, **Try again**). A **Copy to** that cannot start yet stays visible, greyed, with its reason
in one line (see "Get a model" above).

Some models have more than one preset for the same PC and tier (for example a 512K context): **Preset** lets you pick
one. **Default** is what Start runs unless you pick another. Each model's default is the fastest preset BlueOrbit
measured on your kind of PC; with nothing measured there, Vela's own engines come before llama.cpp.

Before you press **Start**, the panel shows:
- the speed of your own runs of this preset on these PCs, for example "41.2 tok/s · prompt 812 tok/s · first token
  0.84 s (your runs, 14 Dec 2026)" (point at it for how many requests it is from), or "Not measured on this PC yet"
  before its first run here. Vela never shows a speed from someone else's PC, a research figure or an estimate;
- the checks of memory, graphics memory, files and disk on each PC, with the numbers;
- anything in the way, such as another model already running on that PC. Each PC runs one model at a time.

**The Start bar** stays at the bottom of the panel while you scroll it. It shows the picture of your choice, the choice
and tier (for example "OFFICE-PC · Accurate"), the engine, and one main button:
- **Start** (**Start both**, **Start all 3**), or **Open chat** and **Stop** while the model runs;
- when something holds Start back, the reason in orange under the button. When there is a fix, the button becomes
  the fix: **Prepare on OFFICE-PC** when the main PC still has to make files the model needs, **Copy to GAMING-LAPTOP**
  when that PC does not have the model yet and the main PC can send it now, **Copy to … again** after a failed copy, **Stop … and start** when only another model is in the way, **Add a second PC** for a model
  that needs two.

When the place you picked runs the model on llama.cpp although the model has a preset on BlueOrbit Vela's own engines
(the own engine does not fit that PC, is not built for its graphics card, or does not run on it), the engine line and
the Start bar both warn you, with the reason: "Runs on llama.cpp here (backup engine, slower)." followed by, for example,
"GAMING-LAPTOP's graphics card has 6.6 GB for Ornith-1.5-35B-A3B; it needs 22.9 GB there at 262,144 tokens.", and Start
reads **Start with llama.cpp instead**. While it runs, the panel, its row under **Running** and the Monitor say
"Running on llama.cpp (backup engine, slower)." with the reason. When Vela's own engine is only held back (for example
by memory), Start stays held back and a second button, **Start with llama.cpp instead**, says llama.cpp can run it
instead (backup engine, slower).

A warning does not stop the start; it stays with the run so you can see why it may be slower. When the only thing
missing is a component on the main PC (an engine or a runtime), the check says "Start gets <component> first." and
**Start** stays on: it downloads and checks that component, then starts the model; its progress shows in the Start
bar.

**Models** remembers the last placement you started for each model and picks it again next time.

### Start, the warm-up, and Stop

Click **Start** (**Start both** for two copies or Mixed). Each PC loads its part of the model in turn. This can take a
few minutes. While it starts, the sidebar under **Running**, **Models** and **Chat** show how far it is: a
percentage, the step it is on (for example "Loading layers"), the time so far and the time left. The percentage comes
from the engine; when Vela can only estimate it, it says "about".

**The warm-up.** Once the model is ready, Vela warms it up with a few short prompts (usually about half a minute, at
most two and a half), so your first answers come at full speed. It says "Warming up" meanwhile. A request of yours
ends the warm-up at once. It can be turned off in **Settings**, **Models**, **Warm a model up after it loads**.

**One automatic restart.** Sometimes an engine starts slowly (a known Windows issue being investigated). The warm-up
watches for this. When it finds it and no request of yours is running, Vela starts that engine again, once, while the
other PC's part keeps running. The model's row then says so. After a good restart it says "The engine started slowly
at first (a known Windows issue being investigated), so Vela started it again once; this start shows no stall." If
it happens a second time, Vela keeps the model running and says "This engine started slowly twice (a known Windows
issue being investigated). Stop and start it again if answers are slow." If a request came in first, Vela does not
restart it, and says so.

**Stop** (the eject icon) works in every state, also while the model is still starting, warming up or restarting.
It is on the model's row under **Running** in the sidebar, under **Running now** in **Models**, in **Chat** next to the
model, and in **Monitor**. For a model that is running, **Ctrl K** and "stop" finds it too. While the model answers
requests, Stop asks once: **Stop now**, **When they finish**, or **Keep it running**. A model that stopped with an
error shows the reason and **Dismiss**.

The speed beside a running model is the speed **now**, shown only while it answers. When it is idle it says "idle",
and the last answer's speed is labelled "last". A figure Vela could not read shows "—" or "not read", with the
reason when you point at it; the dashboard never fills in a number of its own.

### A model's own settings: sampling, context, pictures

**Settings** on a model's row (or beside **Start**) opens that model's settings:
- **Answers** and **Serving** apply to the next request: **Temperature**, **Top P**, **Top K**, **Min P**,
  **Reasoning** and the others the model offers.
- **Model setup** applies at the next start: **Context length**, **Pictures**, **Graphics card** and more. Changing
  these makes the start custom (its speed is not comparable with your runs of the preset), and **Reset to preset**
  undoes it.
- While the model runs, **Save for next start** or **Save and restart**.
- When your sampling differs from the one the speed was measured with, a note says so.

**Context length** lists 8K to 512K. A size the model cannot use is greyed out with the reason and the real maximum.

**Graphics card** (on a PC with two graphics cards or more, an eGPU included) is **Auto**, **All cards** or one of this
PC's cards. **All cards** spreads the model over every card, where the model's engine can do that (otherwise the choice
says why not); one card runs it there alone. A start on several cards that fails before the model is ready starts
again on fewer cards by itself, and a card you chose that is no longer there runs as **Auto**, with a note.

**Auto** runs the model where it should answer fastest:
- where BlueOrbit measured this model on the same cards as yours: on the card (or cards) that answered fastest, or on
  every card when the model was tested on all of them ("Every card: tested with this model");
- else on the one card that holds the most of the model in its graphics memory, and of cards that hold about the same,
  the one with the faster memory. The card that drives your screen counts 1 GB less (the room it keeps for the
  screen); driving the screen is no reason to be picked;
- but when the model is far bigger than any of the cards (more than one and a half times the largest), most of it
  stays in the PC's memory whichever card runs it, and reading a prompt moves that part to the card: then the PC's own
  card wins over an external one, because its connection is many times faster.

When Vela knows the PC's cards, the sentence under **Auto** names the card it picks. On a laptop with an external
graphics card (eGPU) that has more memory than the laptop's own card, Auto picks the external card: more of the model
fits there, so answers are written faster. Everything that crosses its cable is slower, though: the model takes longer
to load, and a long prompt reads more slowly when the model does not fit in that card's memory. If you mostly send long
documents, try the laptop's own card for that model and compare. Auto never changes a card you chose. A few models stay
on the PC's own card until BlueOrbit has measured them on its other cards; their Auto sentence says so.

**Pictures** is **Off**, **Auto**, **CPU reader** or **GPU reader**. It applies at the next start and makes the run
custom. Off is what the measured presets run.
- The **GPU reader** uses about 1.4 GB of graphics memory, which the model would otherwise use. The **CPU reader** is
  slower per picture but leaves the graphics memory to the model. **Auto** picks the GPU reader on a card with 24 GB
  or more, else the CPU reader.
- Only some models can read pictures. GLM-5.3-Flash reads text only; for it, and any other model without a picture
  reader, the setting says why not.

**Remember long conversations** keeps long conversations on this PC's disk, so that a long prompt sent again is
answered in seconds after a restart. No model in this public version offers it yet; where it is not offered, the
setting says why. (While a model runs, its engine may still park long chats on the disk; **Settings**, **Storage**
shows and clears them.)

### Advanced and unsupported: Qwen 4's n-gram table on the SSD ("Engram on SSD")

**This is not a Vela feature, and BlueOrbit does not support it.** It is a recipe other people publish, written here
for experienced users with too little memory for Qwen 4. Vela does not run it, and has not tested or measured it.

Qwen4-35B-A3B carries a large n-gram lookup table (about 20 billion parameters, the `per_layer_token_embd` tensor;
some call it the "Engram") beside its 35-billion-parameter model. The model only looks rows up in it, so the table can
stay on the SSD and be read as needed instead of filling the PC's memory. The Hugging Face publisher AtomicChat
documents a low-memory way to run Qwen 4 like this with llama.cpp's own server: the model file mapped from the disk
(`--load-mode mmap`) and large tensors read lazily (`--lazy-mode on`). They report it running on Linux, on the
processor alone and with their own model files, under a memory limit far below the model's size; BlueOrbit has seen
no such results for Windows or with a graphics card. These are their claims, not BlueOrbit's measurements.

Vela's own Qwen 4 presets use llama.cpp's default loading, and Vela's fit check counts the whole model files (the safe
side), so Vela may say a model does not fit where this recipe would run it. To try the recipe anyway:

1. Stop every model in Vela, so that nothing else uses the memory and the graphics card.
2. Check that the llama.cpp build has the two options: run `llama-server.exe --help` in Vela's llama.cpp folder
   (`%LOCALAPPDATA%\BlueOrbit\vela-engines\llama-b13559-cuda12` on NVIDIA, `...\llama-b13559-vulkan` otherwise; under
   `%ProgramData%\BlueOrbit` for an install for all users) and look for `--load-mode` and `--lazy-mode`.
3. Start it yourself in PowerShell from that folder, listening on this PC only, with the model's first part from
   Vela's models folder (`%LOCALAPPDATA%\BlueOrbit\models` unless you chose another in **Settings**, **Folders**), for
   example:
   ```
   .\llama-server.exe --model "$env:LOCALAPPDATA\BlueOrbit\models\qwen4-35b-a3b\UD-IQ3_XXS\Qwen4-35B-A3B-UD-IQ3_XXS-00001-of-00002.gguf" --host 127.0.0.1 --port 8080 --load-mode mmap --lazy-mode on --ctx-size 4096 --parallel 1 --jinja
   ```
   AtomicChat's check that it worked: a line of the log names `per_layer_token_embd.weight` with "lazy read enabled".
4. Chat with it at `http://127.0.0.1:8080` (llama.cpp's own page), not through Vela. Stop it (Ctrl C) before you start
   a model in Vela again.

It is slower than with the whole model in memory (AtomicChat reports fewer tokens a second under a tighter memory
limit), and how much slower depends on your SSD. The recipe changes none of Vela's files.

## 6. Chat

Open **Chat** and type. Answers appear as they are written, with their speed and the time to the first word. Each
answer's speed says ", greedy" or ", sampled at 0.6" (the temperature it used), so you can compare like with like. A
long prompt shows a bar while the model reads it, with the time left, and a bar shows how much of the model's context
window the conversation fills.

- **Model** picks the running model.
- **Copy**, for a model with two copies: **Any copy** (each answer goes to the copy that will finish it first), or one
  PC by its name.
- **Reasoning**: answers at once, or thinks first; the thinking shows, folded, above the answer.
- **System prompt**, **Temperature** and **Max tokens**: leave a field empty to use the model's own setting.
- **New chat** starts over. Chats stay in this browser only; **Settings**, **This browser**, **Delete all chats**
  deletes every one of them (it asks first).
- **Pictures**: when the model reads pictures, attach one, paste it or drop it on the conversation. Up to 4 pictures
  a message, 5 MB each, PNG, JPEG or WebP. Otherwise the attach button says why not. A picture given as a web link or
  a file path is refused: Vela does not fetch from the internet or open files for a request.

What a model writes can be wrong. Check what matters before you rely on it (see "Terms of Use and privacy").

## 7. Connect other apps

**Connect other apps** in the rail (on a phone: **Settings**, **This browser**, **Connect other apps**) is for coding
agents, chat apps and scripts.

- **Address**: the one address for your apps, with **Copy**. The bar along the bottom of a wide window shows it too.
- **Copy a new key**: makes a key for an app and copies it straight to the clipboard. Paste it into your app now; it
  is not shown again. One key per app lets you revoke one without the others (**Settings**, **API keys**).
- Code samples for Python, JavaScript, PowerShell and the Anthropic SDK, each with **Copy**.
- Most coding agents and chat apps ask for an "OpenAI-compatible" base URL and key: paste the address and the key.

**A model with two copies.** The page says "This model runs as two copies, one on each PC", and lists a name for each
choice, each with its own **Copy**:
- **Any copy**: the model's id. Vela picks the copy that will finish first and keeps each conversation on its copy.
- **Only** and a PC's name: the model's id, `@`, and that PC's name, for example
  `qwen3.8-flash-next-iq3_xxs@OFFICE-PC`. Every request then goes to that copy (a pin).
- An app that can't change the model name can send the header `X-Vela-Node: <name>` instead, with the part after `@`
  as the name.
- The code samples can name one copy: pick **Any copy** or **Only** a PC above them.

**Model names.** Apps can ask for a model by its id or by another name. The names that point at a running model are
listed on this page. Change them in **Settings**, **Model names**.
- **fast** and **smart** are BlueOrbit Vela's own names. They are on from the start.
- A name ending in `*` covers every name that starts the same way: `claude-*` covers `claude-sonnet-4`.
- Names that other companies use, such as `gpt-4o`, are only suggested. They point at a local model only when you add
  them.
- A name answers only while its model runs. Otherwise the app is told which models are running.

By default only apps on the main PC can reach the address. To let other PCs on your network use it, turn on
**Settings**, **Network and sharing**, **Share on your network**. A browser on another PC then asks for a key.

### Chat from a phone or another device on your network

> **Warning: these chats are not encrypted yet.** With **Share on your network** on, a phone, a tablet or another
> computer talks to the main PC over plain HTTP. Your prompts, the answers and the key cross your Wi-Fi or Ethernet
> unencrypted, so anyone else who can watch that network could read them. Use it only on a home network you trust,
> never on public or shared Wi-Fi, and turn it off when you do not need it. (Chats between your own paired PCs take
> another route, which is encrypted off the cable.)

Your phone's web browser can be a chat screen for the models on your PCs. The models still run on your PCs; the phone
only shows the dashboard (on a phone, the screens are in a tab bar along the bottom).

1. On the main PC, open **Settings**, **API keys** and **Create a key**, named for example "Phone". The key is shown
   only once: keep it at hand for step 4.
2. In **Settings**, **Network and sharing**, turn on **Share on your network** and **Save**. It needs a key (step 1)
   and applies when Vela starts again: **Stop BlueOrbit Vela** from its icon, then start **BlueOrbit Vela** from the
   Start menu. Windows Firewall may ask once whether to allow "blueorbit": tick **Private networks** only (see "The
   Windows Firewall question").
3. **Settings**, **Network and sharing** now shows the address **On your network**: `http://`, this PC's address on
   your network, the port (50054 for an install made with Setup), then `/v1`. On the phone, on the same Wi-Fi, open
   that address without the `/v1` at the end.
4. The page asks for a key: type or paste the key from step 1. The phone's browser keeps it until you choose
   **Settings**, **This browser**, **Sign out and forget the key** there.

When you are done, turn **Share on your network** off again. In **Settings**, **API keys**, revoke the phone's key when
you no longer need it, or at once if someone else may have seen it. The same steps work for a browser on another
computer.

## 8. The other screens

The rail on the left (a tab bar along the bottom on a phone) lists the screens: **Chat**, **Models**, **Monitor**,
**Devices**, **Connect other apps** and **Settings**. **Ctrl K** finds a screen, a model or an action by name. The bar
along the bottom of a wide window always shows what runs and how fast, each PC's load and heat, the cable and your
address.

- **Monitor**: what is running and how fast it answers, then live charts for each PC (graphics card use, memory,
  temperature and power) and each answer (time to the first word, reading speed and writing speed). While a long
  prompt is read, **Reading the prompt** shows how far it is and the time left; the last prompt's figures stay after
  it ends. A bar shows how much of the context window is in use. **Tokens used** counts the tokens your apps sent and
  got at your address on this PC (**Today**, **7 days** or **All**): prompts read and tokens generated, and today's
  hours and apps (by the name of the API key each app uses).
- **Share this result**: beside each running model's Stop on **Monitor** (and for the model that last stopped). It
  opens a panel with the exact text that would be shared: a short summary, then the same as data for BlueOrbit's
  tools. It holds the preset, the model and the engine; each PC's Windows version, processor, memory and graphics cards
  (driver, PCIe link, external or not); whether it worked, with Vela's own error and notes; the speeds (answers, prompt
  reading, the first word, the warm-up); the graphics cards' temperatures, power, clocks and free memory during the
  run; the settings that change speed; and Vela's version. No chat text, no PC or user name, no folder, no address, no
  key. Vela sends nothing: **Copy** the text and email it to the contact address in the Terms of Use, or click **Open a
  prefilled report** to open a new report on BlueOrbit's GitHub page with your own GitHub account (it is public there).
  A very long report does not fit in a link: the panel then says so, and you paste the copied text into the report.
  **Save the logs** saves the support bundle (one zip in your Downloads folder, names, addresses and keys taken out):
  look through it, then attach it to your email or drag it into the GitHub report. BlueOrbit uses such reports to mark
  which presets work on which kind of PC and to make Vela faster on such PCs.
- **Devices**: your PCs with their real memory and graphics memory in use, the cable between them (live, as in the
  first run), how they are connected, and PCs nearby. Here you add a PC, test the link and unpair.

On the PCs that run Vela the dashboard never shows example numbers: when it cannot reach Vela it says so. Example
numbers show only when you open the dashboard's files directly, or add `?demo` to the address to try the screens.

## 9. Settings

- **This browser**, first: how this browser is signed in ("signed in on this PC", "from your second PC", or "with a
  saved key"), a link to **Connect other apps**, **Sign out**, and **Delete all chats**: your chats are kept by this
  web browser, not by Vela, so uninstalling Vela does not remove them. The button asks first, in the page.
- **Live figures and logs** has **Keep logs for** (14 days by default, 1 to 90): Vela deletes its logs once they are that
  old, and starts a log file anew when it reaches 16 MB.
- **Network and sharing**, **API keys**, **Model names**, **Start-up**, **Models**, **Storage**,
  **Folders**, **Live figures and logs** and **Updates**. Each section has its own **Save**. A setting that applies when
  Vela starts again says so.
  - **Start-up**: **Start BlueOrbit Vela when I sign in to Windows** (the icon has the same switch), and **Start the
    last placement when Vela starts**.
  - **Models**: **Start a model when an app asks for it**, **Restart a model once after a crash**, **Warm a model up
    after it loads**, **Windows power throttling for the engines** (Off keeps the engines at full speed in the
    background), and what each start leaves free on this PC (from the next start; each PC uses its own values):
    - **Leave free on the display card**: 1 GB by default (0.5 to 4 GB), on the graphics card that drives the screen,
      on top of what Windows and your apps already use there. Choose more if you watch videos, play games or use other
      graphics apps while a model runs. A model's own **VRAM reserve**, where it has one, replaces it for that model.
      It is free memory as the graphics driver reports it: the few hundred MB the driver keeps for itself do not count
      as free. (Not yet for the Inkling 2 Mini presets made for a second PC: on a display card their engine sizes its
      own memory use and can leave less.)
    - **Leave extra free on the other graphics cards**: 0 by default (up to 4 GB), on a card that does not drive the
      screen (an eGPU, a second card), on top of the safety room each engine keeps there. At 0 those cards hold as much
      of the model as they can, the fastest.
    - **Leave free memory for Windows and your apps**: 8 GB by default (4 to 32 GB). Strata models follow it; llama.cpp
      models follow it when you choose more than their own 3.5 GB. On Windows a llama.cpp model also holds at most the
      memory free when it starts less this value; the rest of its model file stays in RAM as cached memory, which
      Windows counts as available and gives to your apps when they need it (its engine log says "working set capped at
      N GiB"). DeepSeek models follow it too: their margin is this value plus 8 GB for the memory the engine uses beside
      it (16 GB at the default, on each PC of a two-PC split with that PC's own value), and at least their own 24 GB on
      one PC.
  - **Storage**: first one line with what Vela's data folder takes on this PC (models, conversations, engines, logs
    and the rest). Then each model's **conversation memory**: the long chats its engine keeps on this PC's disk, both
    the ones **Remember long conversations** saves and the ones a running engine parks while it runs (at most 8 GB a
    model; Vela deletes them within minutes after the model stops). For each model it shows how much disk they take,
    with **Clear…** for each and **Clear all…**. Each asks first, in the page, with the size it frees: they cannot be
    brought back, and the model then reads those prompts again from the start. A model that is running is stopped
    first, and the question says so; its button is **Stop and clear**. Below the list, **Conversation memory limit
    per model** sets how much disk one running model's parked chats may take: **Auto** (8 GB, or a quarter of the free
    disk if that is less; the default), **4**, **8**, **16** or **32 GB**, or **No limit** (the engine's own: up to
    32 GB and a quarter of the free disk). A size larger than a quarter of the free disk is held to that quarter, and
    the setting says so. It applies from the next model start. **Fast return to recent conversations (Maya
    NemoChonk)** (on by default): a NemoChonk model on its own engine keeps up to 4 recent conversations ready in
    memory, so going back to one starts answering at once (about 0.1 s instead of about 3 s for a long one), with the
    same answers. They take at most 2 GB, and only what the memory left free at the start has over **Leave free
    memory**, the model's own memory and the 3 GB it may grow after loading, so **Leave free memory** always holds;
    when not even one conversation (about 400 MB) fits, it is off for that start. At a stop the engine writes a small
    file (its header only) in Vela's data folder, which Vela then deletes. Off keeps none. It applies from the next
    model start, on each PC with its own setting.
  - **Folders**: **Models folder**, and **Workspace folder**, which can stay empty: Vela finds its engines by itself,
    and a folder there is only one more place to look. **Move models…** moves Vela's models to another folder on this
    PC (one of your other drives is a click), from this PC's own Vela page: to another drive every file is copied and
    checked against its SHA-256 first, and only then does Vela use the new folder and remove the old copies; on the
    same drive each model's folder is renamed, nothing is copied. Files read in place stay where they are. Not while a
    model runs; a move that was cut off goes on with **Go on**. A download that does not fit on the drive the models
    are on says so and offers that move, to the fastest drive with room.
  - **Updates**: whether a newer version is available, **Check now**, **Check for updates** (on: once a day) and
    **Update source** (see "Updates").
- **Windows Defender**: **Let Windows Defender skip model folders (faster loading)** (on by default), one line that
  says where it stands (on, with the folder; not yet, with **Let Windows Defender skip it (Windows will ask)**; off;
  or why Windows refused), the folders Vela added, and any question still open about a folder you added or moved. Off
  takes Vela's folders away again; Windows asks first (see "Windows Defender and the models folder").
- **Components**: what this PC has installed to run its models (its engines, the CUDA runtime, Python and its
  packages), each with its version, its size and its source (NVIDIA, GitHub, python.org, PyPI, or BlueOrbit's own).
  **Remove** shows on a component that no model on this PC needs, and frees its space; a model that needs it again
  fetches it again. Components the models on this PC use cannot be removed here.
- **Appearance**: the theme and the animations, kept in this browser only.
- **About**, at the end: the BlueOrbit Vela version on each PC, by its name. When the two PCs run different versions,
  it says "The two PCs run different versions. Install the same version on both." With three or more PCs it lists
  each PC's version and says "Install the same version on every PC." A PC that is offline shows its version when it
  connects. Below that, links open the **Terms of Use**, the **Privacy Notice** and the **Third-party notices** (see
  "Terms of Use and privacy").

A model's own settings (sampling, context, pictures) open from **Models** (see "A model's own settings").

## 10. The icon, starting with Windows, and stopping

On the main PC, BlueOrbit Vela runs in the background. Its icon, a blue planet with a gold ring, sits in the
notification area by the clock. If you do not see it, click the small **^** arrow there; you can drag the icon onto the
taskbar to keep it in sight. Closing the browser tab does **not** stop BlueOrbit Vela: it keeps running, and apps can
still use your models.

- **Click the icon** to open the dashboard again, signed in.
- **Point at it** to see what it is doing: starting, running, which model runs, or stopped. A green dot on the icon
  means a model is running.
- **Right-click it** for the menu:
  - **Open dashboard**.
  - **Start with Windows**: ticked, BlueOrbit Vela starts by itself when you sign in to Windows (it waits here, by the
    clock, and opens no browser). Click it to turn it on or off. The same switch is in **Settings**, **Start-up**. It
    is off unless you turn it on. Windows also lists it in Task Manager, under **Startup apps**.
  - **Stop BlueOrbit Vela**: stops it cleanly. If a model is running, it asks first; the model stops on both PCs and
    the graphics cards go back to normal. The icon then goes away.
- If the icon turns **grey** and says "stopped", BlueOrbit Vela ended by itself. Click the icon and choose **Start
  BlueOrbit Vela** to start it again, or **Close this icon**.

Other ways to stop:
- **A model:** **Stop** on its row (see "Start, the warm-up, and Stop").
- **The main PC:** the Start-menu entry **Stop BlueOrbit Vela** does the same as the icon's Stop.
- **The second PC:** started from **BlueOrbit Vela Node**, it has the same icon by the clock: right-click it, **Stop
  BlueOrbit Vela**. Started by the sign-in task, it runs in a minimized black window: click it and press **Ctrl+C**.
  Both stop cleanly: the model stops and the graphics card goes back to normal.

When you sign out or shut down, the icon asks BlueOrbit Vela to stop cleanly first.

## 11. Updates

An update is a release signed by BlueOrbit. Vela installs only a release whose signature and files check out, and
only when you choose to.

### Vela tells you when there is a new version

Vela asks GitHub once a day, while it runs, whether a newer version is on BlueOrbit's releases
(https://github.com/blue0orbit/vela/releases). It sends nothing about you or your PC: only its own name and version (and
your IP address reaches GitHub, as with any connection).

- A newer version shows in **Settings**, **Updates** ("BlueOrbit Vela <version> is available.") and as one quiet line
  in the bar at the bottom of the page; click the line to open Settings.
- **Update now** downloads that version's Setup from GitHub, checks it against BlueOrbit's signature, opens it and
  closes Vela while Setup runs; Setup offers to open Vela again at its end. It refuses while a model runs on this PC:
  stop it first. A second PC does not look by itself: update it with the same version's Setup, or with `blueorbit
  update` there (below).
- **Not now** takes the line off the bottom bar; the version stays in Settings until you install it.
- **Check now** asks GitHub at once.
- **Check for updates** off: Vela never asks GitHub by itself (**Check now** still asks once when you press it).

### With Setup

1. Download the new version's `BlueOrbitVela-Setup-<version>.exe` from https://github.com/blue0orbit/vela/releases/latest.
2. Check it: in PowerShell, `Get-FileHash <the file> -Algorithm SHA256` must print the SHA-256 the release page (and its
   `SHA256SUMS.txt`) lists for it. If it differs, delete the file and do not run it.
3. Run it. It stops BlueOrbit Vela first. Your pairing, keys and models are kept. For an all-users install, Windows
   asks for permission again: click **Yes**.
4. Do the same on every other PC. All your PCs should run the same version. **Settings**, **About** shows each PC's
   version.

With a full release folder (not on the GitHub release), check it first with the `update\verify-release.ps1` of your
install (`-ReleaseDir <the release folder> -InstalledDir <the install folder>`): it must end with **PASS release
verified**, and it refuses an older release than the one installed.

### With `blueorbit update`

Stop any running model first. Then, in PowerShell, on each PC:

```
& "$env:LOCALAPPDATA\Programs\BlueOrbit\blueorbit.exe" update
```

(for all users: `C:\Program Files\BlueOrbit\blueorbit.exe`). With no update source set (the usual case), this takes the
newest version from BlueOrbit's GitHub releases, exactly as **Update now** does: it checks BlueOrbit's signature on
the release, downloads that version's Setup, checks it against the signed SHA-256, and refuses a version that is not
newer than yours. Then it starts that Setup silently and ends; Setup waits for it, stops BlueOrbit Vela if it runs,
updates it in its own folder (your pairing, keys, models and the PC's role are kept) and does not open it again: open
BlueOrbit Vela from the Start menu a minute later. `blueorbit status` shows the new version. `update --github` asks
GitHub even when an update source is set.

- `--check` only says whether a newer, correctly signed version is there; it downloads no Setup.
- `--json` prints one JSON object (for scripts and AI agents, see `AGENT_INSTALL.md`).
- It refuses while a model runs on that PC, and in a copy that Setup did not install (a release folder).
- For an all-users install, from a normal window, it downloads and checks the Setup and tells you to run it (it asks
  for administrator rights); from a window opened with **Run as administrator** it runs it silently itself.
- If GitHub does not answer, it says so in one line and changes nothing.

**From a release folder or your own network.** `update --from <the release folder>` takes a full release folder (not
on the GitHub release) or an address on your own network instead. It checks the signature and every file the same
way, and copies the update into BlueOrbit Vela's own folder; close BlueOrbit Vela and open it again: it installs the
update as it starts. `--allow-downgrade` goes back to an older release from such a folder. **Settings**, **Updates**,
**Update source** can remember the folder (or address), so that `blueorbit update` alone uses it; that path never
uses an address on the internet. For an all-users install, it keeps the update and tells you to run its Setup
instead.

## 12. Uninstall

1. Open **Settings**, then **Apps**, then **Installed apps**.
2. Find **BlueOrbit Vela** and click **Uninstall**.

For an all-users install, Windows asks "Do you want to allow this app to make changes to your device?": click **Yes**.

The uninstaller first stops BlueOrbit Vela if it is running. If it cannot, it tells you and removes nothing: stop it
(the icon's **Stop BlueOrbit Vela**, or close the node's minimized window) and try again. It also removes the start at
sign-in (for BlueOrbit Vela and for the node), the clocks task "BlueOrbit Vela Clocks" (all-users installs), and the
firewall rule if Setup added one (an install "for all users"). It takes away every folder Vela let Windows Defender
skip, and only those (for a "for me only" install Windows asks once; if you say **No**, they stay, and the message says
where to remove them: **Windows Security**, **Virus & threat protection**, **Manage settings**, **Exclusions**). It
removes every component Vela installed (engines, runtimes, Python), whatever you answer below: none is left behind.
It does **not** change the cable network's type: if you set it to Private yourself, change it back in **Settings**,
**Network & internet** if you want.

Then it asks: **Also delete the BlueOrbit Vela data folder?**
- **No** (the default) keeps it: `%LOCALAPPDATA%\BlueOrbit`, or `C:\ProgramData\BlueOrbit` for an all-users install.
  Install again later and everything is still there: the pairing, your keys, the logs and your models.
- **Yes** deletes it. The PC forgets its pairing and keys, and the two PCs must be paired again. Models can be very
  large, so this can free a lot of space. Saved long conversations (**Remember long conversations**) are in it too and
  go with it. It cannot be undone.

Your chats are not in the data folder: your web browser keeps them. To delete them, use **Settings**, **This browser**,
**Delete all chats** before you uninstall (or clear your browser's site data for `127.0.0.1`). If you install Vela again
with a new data folder, it deletes the earlier install's chats the first time you open it.

Model files Vela read in place from another program's folder (see "Files already on this PC") are never changed or
deleted by Vela.

**From PowerShell.** Stop any running model first, then:

```
& "$env:LOCALAPPDATA\Programs\BlueOrbit\blueorbit.exe" uninstall --yes
```

It runs the same uninstaller, silently (`--yes` means you want it removed; without it, it asks first). It keeps the
data folder and prints where it is; `--remove-data` instead lets the uninstaller ask its question above, in its own
window. Run from the install folder's own `blueorbit.exe` (as above), the command ends at once and the uninstaller
finishes a moment later. It refuses while a model runs on this PC. For an all-users install
(`C:\Program Files\BlueOrbit\blueorbit.exe`), run it in a PowerShell window opened with **Run as administrator**: from
a normal window it says so and removes nothing.

## 13. Troubleshooting

**"BlueOrbit Vela took too long to answer."**
The dashboard waits about 10 seconds for each answer from BlueOrbit Vela (a minute for where each model can run).
When that runs out, a screen says, for example, "Could not load models: BlueOrbit Vela took too long to answer." with
**Try again**. This often happens just after Vela starts, or while a big model loads. Wait a moment and click **Try
again**.
- Under **Models**, "Working out where each model can run…" can take a while on the first look. When it is slow, it
  says "BlueOrbit Vela is taking a while to answer this. It keeps trying." **Try now** asks again.
- The bottom bar says **Reconnecting…** or "Updated … s ago" when the live figures stop coming, so an old figure is
  never shown as live.
- If it keeps happening, check the icon by the clock: is BlueOrbit Vela running? After 30 seconds without an answer
  the dashboard shows **BlueOrbit Vela is not answering**, and switches back by itself once it answers.

**A model is too big for this PC.**
Start says so in one sentence with the numbers, for example "Qwen3.6-35B-A3B UD-Q4_K_XL needs about 23.9 GB of memory
and DESK has 13.1 GB, so it was not started there." Nothing was started. Pick a smaller model or quant, or run it on a
PC with more memory (see `REQUIREMENTS.md`).

**"Prompts will be slow this time: another program is using the graphics card's memory. Close it and start again for
full speed."**
DeepSeek shows this on its row under **Running now** when, as it loaded, other programs held too much of the graphics
card's memory for it to read prompts the fast way. The model runs and answers, but it reads your prompts much more
slowly this time, so a long prompt takes a long while before the answer starts. To get full speed back:
1. Close the program that uses the graphics card (for example a game, a video editor or another AI app).
2. Click **Stop** on DeepSeek, then **Start** again.

On two PCs the sentence names the PC: close the program there. If the next start has the memory it needs, the sentence
does not show. Vela never stops the model for this.

**"GPU clocks not locked on <PC>: speed may be a little lower."**
No model in this version locks the graphics card's clocks, so this note should not show. For a model that does (a
two-PC split), Vela holds the card at a steady high speed so both PCs keep pace. Locking the card needs administrator
rights, but Vela itself always runs with normal rights. You do not have to do anything for it:
- **Installed for all users**: Setup adds a small Windows task, "BlueOrbit Vela Clocks", on each PC it installs. It
  does one thing only: it locks the card's clocks while a model that uses the lock runs, and resets them when the run
  stops. It runs in the background with no window. Vela asks it each time, whether Vela started when you signed in or
  from the Start menu.
- **Installed for you only**: there is no such task, so Vela runs the model with the card unlocked and shows this note
  with the run. The model works; it may be a little slower.
- If that task does not answer within about 10 seconds, the model starts with the card unlocked and this note too, and
  the card is reset when the run stops.

If a run says Vela "does not run an engine from it as administrator", BlueOrbit Vela was started as administrator,
which it never needs, and a folder it runs code from can be changed by other accounts, so it did not start the model
that way. Started the usual way (the Start menu, or when you sign in), it runs the model with normal rights.

Vela lets go of the card when the run stops. If the card stays fast after a crash, start **BlueOrbit Vela Node** once:
it resets the card when it starts. A restart of the PC also resets it.

**"<Model> did not start: <PC> runs an older BlueOrbit Vela, and this model needs the same version on both PCs."**
A split model needs the same version on both of its PCs. Install the newer version on the PC the sentence names (see
"Updates"), then click **Start** again. Nothing was started. The other way round, a second PC with a newer version than
its main PC says "<Model> did not start on <PC>: the main PC runs an older BlueOrbit Vela, which does not send the key
that links the two PCs." Install the same version on the main PC too. You never import a key for a split.

**A component download failed.**
Vela tries each download up to three times and goes on where it stopped. If it still fails, one sentence says which
component and why (for example no connection to its source, or a file that does not match its SHA-256, which is then
not used). Nothing half-downloaded is used. Click the action again when the connection is back (or, with an offline
package, install from it: see "What the GitHub release holds").

**A model needs a component this PC does not have yet.**
On the main PC, the check before Start says "Start gets <component> first." and **Start** stays on: it downloads and
checks that component (one line shows the download), then starts the model. On another PC, the sentence names that PC
and the missing component: the model's components line on the main PC offers to get it (see "Components"), or put an
offline package on that PC and run `blueorbit install --components <the folder>` there.

**A ninth PC is refused.**
Vela works with up to 8 PCs. To add another, unpair one on **Devices** first, then pair the new one.

**The PCs cannot see each other over the cable.**
Windows often calls the cable connection "Unidentified network" and puts it on **Public**. With Vela's firewall rule
that is fine: the rule works on Public and Private networks alike, and while the PCs are connected **Devices** shows
no warning about it. Without the rule, Windows Firewall keeps the PCs apart. The cable panel (in setup, on
**Devices**, and on the second PC's page) then says **Windows blocks the cable on this PC.**, or **The other PC blocks
the cable.** when it is the other PC. To fix it:
- click **Allow BlueOrbit Vela to use the cable** on the PC that is blocked, then **Yes** when Windows asks (see "The
  one button"). It adds Vela's firewall rule, for the cable only; or
- run Setup again on that PC "for all users" and leave **Let your two PCs reach each other over the cable through
  Windows Firewall** ticked; or
- when the button does not show (a copy not installed with Setup): in **Windows Security**, **Firewall & network
  protection**, **Allow an app through firewall**, allow **blueorbit** on both **Private** and **Public** networks.

Also check that the cable is plugged in on both ends, and that both PCs run BlueOrbit Vela.

**"<PC> stopped answering: it may be asleep or its cable unplugged."**
The main PC lost the other PC: it went to sleep, its cable was pulled, or BlueOrbit Vela was stopped there. You do not
have to do anything: Vela keeps calling it and connects again by itself as soon as it answers. A model that was running
on it starts again by itself then ("Vela starts its part again when it answers"). A model you start meanwhile is
refused with that sentence; start it again once the PC is back.
- While the main PC is connected and the other PC is plugged in, or while a model runs there, Vela keeps the other PC
  awake: its screen may go off, but Windows does not put it to sleep for sitting idle. With nothing running and no main
  PC (or on battery with nothing running), Windows may let it sleep as usual. `powercfg /requests` (in a terminal run
  as administrator) shows why: "BlueOrbit Vela: the main PC is connected and may start a model here" while only the
  main PC is connected, "BlueOrbit Vela: this PC runs part of a model for the main PC" while a part runs there.
- Closing a laptop's lid is different: Windows does what its lid setting says, and Vela never changes that. If
  closing the second PC's lid would stop its part, the cable panel says so in one note. Keep the lid open while you use
  it with Vela, or choose "Do nothing" for "When I close the lid" (plugged in) in Windows' power settings.
- Installed for all users, the second PC's node runs in the background, so a screen that goes off does not pause it.
  Installed "for me only", it runs in your session, where Windows may pause it when the laptop goes into standby.

**Pairing or reconnecting is slow.**
Pairing can take about 20 seconds, and reconnecting about 10 seconds. Wait half a minute before you try again.

**The dashboard asks for a key on this PC.**
The dashboard signs you in by itself when you open it from the Start menu or the icon by the clock. A bookmark or a
tab left open for more than 7 days, a restart of BlueOrbit Vela, or **Sign out** ends that: open it from the icon
again. Opening it by another name (such as `http://<PC name>.local:50054`) asks for a key too: use
`http://127.0.0.1:50054` on this PC.

**The dashboard does not open.**
Wait 90 seconds after you click **BlueOrbit Vela**. If nothing happens, a message says why. If another program uses
the same port, it says so and starts nothing.

**Another Windows account on the PC cannot start an all-users install.**
Everyone sees its Start-menu entries, but its data folder belongs to the account that installed it. Start it from
that account.

**Where the logs are.**
`%LOCALAPPDATA%\BlueOrbit\logs` (for an all-users install: `C:\ProgramData\BlueOrbit\logs`). `blueorbit.log` is
BlueOrbit Vela's own log for today; earlier days are `blueorbit-<date>.log`. `launcher.log` is the Start-menu
launcher's log. Logs older than **Keep logs for** (14 days by default) are deleted by themselves. Vela's own logs never
hold your prompts or answers, but an engine's own log may hold parts of them: read a log before you send it to anyone.

**Still stuck?**
Write to the contact address in the Terms of Use (section 15, "Contact"), with your Vela version (**Settings**,
**About**), what you did and what the screen said. A security problem: see `SECURITY.md`.

## 14. Terms of Use and privacy

Setup asks you to accept the **BlueOrbit Vela Terms of Use** before it installs. In short: Vela is free for personal
use, academic teaching and research, evaluation at any size, and production use (business use included) under
USD 1,000,000 of Total Finances, inside your own products too; an organisation at or above that, or a hosted API or
service that offers Vela or its models to others, needs a commercial licence from BlueOrbit (the terms give the address to ask); the terms include the **BlueOrbit Vela
License** (Business Source License 1.1), also `LICENSE.txt` in the install folder; the models and the third-party parts
keep their own licences, and some models do not allow commercial use; and you are responsible for how you use what the
models write. An install with `blueorbit install --yes` accepts the terms too (see `AGENT_INSTALL.md`).

The **Privacy Notice** says what Vela does with information. In short: your chats stay on your PCs, Vela sends nothing
to BlueOrbit (no telemetry, no tracking), once a day it asks GitHub whether a newer version is published (you can turn
that off), and otherwise it uses the internet only for what a model you choose needs (its files from Hugging Face, and
the components it needs on this PC from their official sources, each named there), conversations
and model copies between your paired PCs over Wi-Fi are encrypted (over the cable they go directly between your own
PCs; to a PC with an older Vela they are not, and Vela says so), its logs are deleted after 14 days, and it
announces your PC (never its hardware, and its name only before it is paired) only where your other PC needs to find
it. The connection to a phone or another device you let in with **Share on your network** is not encrypted yet (see
"Chat from a phone or another device on your network").

Vela keeps a few secrets on each PC's disk: the PC's own identity key, its list of paired PCs, Vela's own keys and
the API keys you create. Windows' file permissions let only your account (and Windows itself) read them, and the keys
are sealed with Windows' data protection using this PC's key, so a copy of Vela's data folder holds no key that works.
A program on this PC under your account can still open them, so turn on BitLocker or device encryption to protect them
if the disk is lost or stolen (`SECURITY.md`, "Keys at rest").

Where to read them:
- the Start menu: **BlueOrbit Vela Terms of Use** and **BlueOrbit Vela Privacy Notice**;
- the dashboard: **Settings**, **About**, which also links to the **Third-party notices** (the licences of the parts
  Vela is built from);
- the install folder: `TERMS.txt`, `PRIVACY.txt` and `THIRD_PARTY_NOTICES.txt`.

The Terms of Use are version 1.0 of 2 December 2026, and the Privacy Notice version 1.1 of 21 December 2026; a release
that changes them says so, and Setup shows the new Terms of Use. Each model you download has its own licence: Vela shows
it, and **Accept the licence and download** is your agreement with the model's publisher (see "Get a model").
