# What BlueOrbit Vela needs

This page says what a PC needs to run BlueOrbit Vela and its models. Some figures are **rules** Vela uses to decide
what fits a PC (written into Vela, not measured on your PC); others were **measured** on BlueOrbit's test PCs. Each
figure says which. Vela checks every start against the PC it runs on and says, in one sentence with the numbers, when
something does not fit; nothing starts then.

## Windows

- Windows 10 or Windows 11, 64-bit, on an x64 (Intel or AMD) processor. Windows on Arm is not tested.
- No administrator rights are needed: Setup installs for your account by default. An install for all users (with
  administrator rights) adds the firewall rule for a cable between your PCs, and a Windows task that holds the graphics
  card at a steady speed (its clocks) for the models that use it; no model in this version does (see the user guide).

## What runs the models on your PC

Vela looks at the PC's graphics and picks by itself:

| This PC has | It runs models with |
|---|---|
| An NVIDIA RTX 20 series card or newer, with driver 580 or newer | BlueOrbit Vela's own engines (Strata's engines for Qwen3.8-Flash-Next, Qwen4-35B-A3B, Qwen3.6-35B-A3B, Ornith-1.5-35B-A3B and Inkling-2-Mini; the GLM engine for GLM-5.3-Flash, on RTX 40 and 50 series cards only), and llama.cpp for the models they do not run (NemoChonk-Nano-95B-A7B in this version) |
| An NVIDIA card with an older driver, or an older NVIDIA card (GTX 900 series and newer) | llama.cpp, CUDA 12 build. It needs driver 528 or newer on an RTX 30 or 40 card, 551 or newer on the others |
| AMD or Intel graphics (Radeon, Arc, Iris Xe), or an NVIDIA card the CUDA 12 build cannot run | llama.cpp, Vulkan build |
| No graphics llama.cpp can use (or only older Intel UHD graphics) | llama.cpp on the processor alone (slow) |

These are rules: which cards each engine build has code for, and the drivers those builds need. Strata's engines have
code for the RTX 20 series and newer; the GLM engine BlueOrbit builds has code for the RTX 40 and 50 series only, so an
RTX 20 or 30 series card is not offered GLM-5.3-Flash. A newer NVIDIA driver from
Windows Update or nvidia.com brings Vela's own engines back to a PC that has a recent card. A card older than the RTX 20
series is not offered Vela's own engines.

Vela's llama.cpp is the official build b13559 (published as a pre-release on llama.cpp's GitHub releases page). Vela
refuses any llama.cpp older than b8146: older builds have known flaws in how they read GGUF model files.

**What has been tested** (measured, December 2026): Vela's own engines on NVIDIA RTX 40 and 50 series laptop cards,
and NemoChonk-Nano-95B-A7B with llama.cpp's CUDA build on an RTX 40 series laptop card together with an RTX 3080 in a
Thunderbolt enclosure. The llama.cpp paths for older NVIDIA cards, AMD, Intel and the processor alone are written and
checked by tests but have not yet been run on such a PC. In Vela, a model BlueOrbit has not run on its own PCs carries
an **Untested** chip, and the speeds Vela shows come only from your own runs on your PC.

## Memory

**The rule Vela uses** for a model on one PC with llama.cpp, and to pick the first model it offers you:

- A model may use the PC's memory less **3.5 GiB, about 3.8 GB** (kept for Windows and your other programs), plus its
  graphics card's own memory less **1 GiB, about 1.1 GB**.
- A model needs **its file's size plus 1 GiB** (at the smallest context, 4K tokens). What is left beyond that buys a
  longer context: 32K tokens with 12 GiB or more left, 16K with 6 GiB, 8K with 3 GiB, else 4K.

(1 GiB is 1.07 GB.) What this means for the models Vela offers first:

| First model | File | Needs about | Fits, for example (by the rule) |
|---|---|---|---|
| Inkling-2-Mini GSQ-RCO-IQ3_S (llama.cpp) | 11.4 GB | 12.5 GB | a 16 GB PC with no graphics card |
| Inkling-2-Mini UD-Q4_K_XL (llama.cpp) | 17.6 GB | 18.7 GB | 16 GB of memory and an 8 GB graphics card, or 24 GB of memory |
| Ornith-1.5-35B-A3B Q4_K_M (Vela's own engine) | 21.7 GB | 22.8 GB | 32 GB of memory and an NVIDIA RTX card |
| Qwen3.6-35B-A3B UD-Q4_K_XL (Vela's own engine) | 22.9 GB | 23.9 GB | 32 GB of memory and an NVIDIA RTX card |

With **8 GB of memory or less**, no model in the catalogue fits yet, and Vela says so. A PC with 16 GB of memory and an
8 GB NVIDIA card is offered Inkling-2-Mini with llama.cpp rather than the 35B models.

**What a start leaves free** (Settings, **Models**; each PC uses its own values, from the next start):

- **Leave free memory for Windows and your apps**: 8 GB by default (4 to 32 GB). Strata's engines follow it;
  llama.cpp keeps its own 3.5 GiB unless you choose more.
- **Leave free on the display card**: 1 GB by default (0.5 to 4 GB), on the graphics card that drives the screen, on
  top of what Windows and your apps already use there.
- **Leave extra free on the other graphics cards**: 0 by default (up to 4 GB), so a second card or an eGPU holds as
  much of the model as it can.

**Vela's own engines** keep part of a model on the graphics cards and the rest in memory, by each engine's own fit
rule. Vela's planner works out each preset's placement and shows its checks (memory, graphics memory, files, disk)
with the numbers before you press Start. These are rules too.

**The big models** run on one PC in this version, with enough memory: Vela's checks say before anything starts whether
one fits. For example, GLM-5.3-Flash is supported with a 16 GB NVIDIA RTX 40 or 50 series card and 64 GB of memory (an
estimate; 48 GB or more is allowed, not tested, and may be much slower), and NemoChonk-Nano-95B-A7B needs about 60 GB of
memory free when it starts on a PC with a graphics card. GLM-5.3-Flash can also be split over two PCs joined by a
Thunderbolt or USB4 cable (each with an NVIDIA RTX 20 series card or newer and the model's files): Vela plans the split
for the two PCs at each start, leaving each card room for its prompt buffers (an 8 GB card that drives its screen takes
fewer layers and reads prompts in smaller chunks; a card too small for them at any split point, such as a 4 GB one, is
refused before anything starts). When they cannot hold all of it together, Vela says so before anything starts: it runs
split anyway only when that is still faster than either PC alone, and otherwise names the PC to start it on.

## Disk

- The app itself is small. Its data folder (`%LOCALAPPDATA%\BlueOrbit`) holds the models, logs (kept 14 days by
  default, 16 MB a file) and settings.
- **Models**: from about 11 GB (the smallest Inkling-2-Mini) to about 131 GB (the largest Qwen3.8-Flash-Next, NVFP4)
  each, as listed in Vela's catalogue (the publishers' own file sizes). Vela shows the size before it downloads
  anything.
- **Components** (the engines and what they need, fetched only when a model needs them; sizes from Vela's component
  catalogue, December 2026):

| This PC | Download | On disk |
|---|---|---|
| NVIDIA RTX 20+ with driver 580+, a one-PC Qwen3.8-Flash-Next preset | about 572 MB | about 799 MB |
| The same, everything a main PC may run (Strata's engines, the GLM engine on an RTX 40 or 50 series card, llama.cpp) | up to about 3.0 GB | up to about 4.7 GB |
| Older NVIDIA (CUDA 12 build of llama.cpp) | about 799 MB | about 1.46 GB |
| AMD or Intel graphics, or processor only | about 31 MB | about 61 MB |

- **Conversation memory**: while a model runs, its engine may park long chats on this PC's disk (at most 8 GB a model by
  default; **Settings**, **Storage** shows and clears them). Vela deletes them within minutes after the model stops.
- When Vela copies a model to another PC, it keeps 1 GB free there.

## Two PCs and more

- Pairing, one-PC models on any PC, copies of a model, Mixed (a different model on each PC) and copying models all work
  over Wi-Fi or Ethernet, with the PCs on the same network and ordinary IPv4 addresses.
- Up to 8 PCs: the main PC and 7 more.
- A Thunderbolt 4 or USB4 cable between the main PC and the second PC (in the ports marked with the lightning symbol,
  with Thunderbolt or USB4 networking on both) makes model copies between them faster. Splitting one model across those
  two PCs (GLM-5.3-Flash in this version) needs that cable.
- Use the same version of Vela on every PC you pair.

## An external graphics card (eGPU)

- An eGPU (a graphics card in a Thunderbolt or USB4 enclosure) counts as another graphics card of its PC.
- Each model's **Graphics card** setting picks which cards it uses: **Auto**, **All cards** (where the model's engine
  can use several cards) or one card. A start on several cards that fails before the model is ready starts again on
  fewer cards by itself.
- More graphics memory lets more of a model sit on the cards. The Thunderbolt or USB4 link to an eGPU carries far less
  than a slot inside a PC, though: Vela's planner counts it at about a quarter of an internal slot's bandwidth (an
  estimate) and says so on a plan that uses an eGPU. How much an eGPU helps depends on the model; the speeds Vela shows
  are your own runs.
- A card on an OCuLink or M.2 adapter reads as an internal card.

## The internet

- To download the models you choose (from Hugging Face) and the components they need (NVIDIA's CUDA runtime from
  NVIDIA, llama.cpp and Strata from their GitHub releases, Python from python.org and its packages from PyPI, and
  BlueOrbit Vela's own engines from BlueOrbit's components release on GitHub). The Privacy Notice lists every address.
- Once a day, to ask GitHub whether a newer version of Vela is published. It sends nothing about you, installs nothing
  by itself, and **Settings > Updates > Check for updates** turns it off.
- Once a model and its components are on your PC, it runs without the internet.
- No account, no sign-in, and nothing is sent to BlueOrbit.
