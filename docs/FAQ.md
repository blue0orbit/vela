# BlueOrbit Vela: questions and answers

Short answers. The [user guide](USER_GUIDE.md) has the details, and [REQUIREMENTS.md](REQUIREMENTS.md) what a PC needs.

## About Vela

**What is BlueOrbit Vela?**
A Windows app that runs large AI language models on your own PCs: on one PC, or on several, each running its own
model or a copy of one. You chat in your browser, and your other apps can use the models through one local,
OpenAI-compatible address.

**Is it free?**
Yes, for most people: personal use, academic teaching and research, evaluating and testing at any size, and work or
business use by a person or organisation whose Total Finances (yearly revenue, all funding raised or yearly budget,
whichever is highest, counted with its group) are under USD 1,000,000. An organisation at USD 1,000,000 or more, or
anyone offering Vela or its models to others as a hosted API or service, needs a commercial licence from BlueOrbit
(Terms of Use, section 3, and the BlueOrbit Vela License in the same file; also `LICENSE.txt` in Vela's install
folder). Using Vela inside your own product or service is not a hosted service: under USD 1,000,000 it is free. Each model keeps its own licence, which Vela shows before you download it; some models do not allow
commercial use.

**How do I get a commercial licence?**
Write to the contact address in the Terms of Use (section 15) with your organisation's name and website, what you want
to use Vela for (inside your organisation, in a product, or as a hosted service), roughly how many PCs or users, and
when you need it.

**Where do I get it?**
From BlueOrbit's GitHub releases: https://github.com/blue0orbit/vela/releases. 0.0.44 is the first public version.

**Do I need an account or the cloud?**
No. There is no account and no online service: Vela runs only on your PCs.

## Privacy

**Does Vela send my chats or anything else to BlueOrbit?**
No. No telemetry, analytics, crash reports or tracking. Your chats stay in your browser on your PC, and your models on
your PCs.

**What does Vela use the internet for?**
Two things only. To download the models you choose (from Hugging Face) and the components they need on your PC (from
NVIDIA, GitHub, python.org and PyPI, and BlueOrbit's own engines from BlueOrbit's components release on GitHub). And
once a day to ask GitHub whether a newer version of Vela is published, sending nothing about you; **Settings > Updates >
Check for updates** turns that off. The Privacy Notice lists every address.

**Does Vela work offline?**
Yes, once a model and its components are on your PC: chatting needs no internet. Only getting a new model (or a
component it needs) and the daily update check use it.

**Can other people on my network see my chats?**
Not by default: the address for your apps listens only on your own PC. If you turn on **Share on your network**,
other devices need a key you made, **but what they send and receive is not encrypted yet**: anyone else who can watch
your Wi-Fi or Ethernet could read those chats and the key. Between your own paired PCs, chats and model copies over
Wi-Fi or Ethernet are encrypted; over the cable they go directly between your PCs. See [SECURITY.md](../SECURITY.md).

**Can I chat from my phone?**
Yes, in the phone's web browser, on the same home network: make a key, turn on **Share on your network**, and open
the address Settings shows (user guide, "Chat from a phone or another device on your network"). The models still run
on your PCs. **Warning: these chats are not encrypted yet**, so use it only on a home network you trust, never on
public or shared Wi-Fi, and turn sharing off when you are done.

**Which secrets does Vela keep on my disk, and are they encrypted?**
Each PC keeps its own identity key (for pairing and the encrypted channel between your PCs), its list of paired PCs,
the API keys you create and Vela's own keys, in Vela's data folder. Windows' file permissions let only your account
(and Windows itself) read them, and the keys are sealed with Windows' data protection using this PC's key: a copy of
that folder (a backup, the folder taken to another PC) holds no key that works. A program running on this PC under
your account or as an administrator can still open them, and so can someone with the whole disk, so turn on BitLocker
(or Windows' device encryption). The list of paired PCs holds public keys only and is not sealed. Details:
[SECURITY.md](../SECURITY.md), "Keys at rest".

**How do I delete everything?**
**Settings**, **This browser**, **Delete all chats**; then uninstall Vela and answer **Yes** to "Also delete the
BlueOrbit Vela data folder?" (user guide, "Uninstall").

## Hardware

**Do I need two PCs?**
No. One PC runs every model that fits it. More PCs each run a model of their own, or a copy of one. GLM-5.3-Flash can
also be split over two PCs joined by a Thunderbolt or USB4 cable: Vela plans the split for your two PCs (where the model
is cut and which graphics card each uses) each time it starts. When the two cannot hold all of it, Vela starts it split
only if that is still faster than either PC alone, and otherwise says which PC to start it on.

**Do I need an NVIDIA graphics card?**
No. With an NVIDIA RTX 20 series card or newer and driver 580 or newer, Vela uses its own engines; GLM-5.3-Flash needs
an RTX 40 or 50 series card. Any other PC (an older NVIDIA card or driver, AMD or Intel graphics, or no graphics card)
runs models with llama.cpp, which Vela picks by itself. NemoChonk-Nano-95B-A7B runs
with llama.cpp on every PC in this version. Without a usable graphics card the processor runs the model, which is
slow.

**How much memory do I need?**
About 16 GB for the smallest model in the catalogue. More memory, or a graphics card's own memory, lets bigger models
run. The rule Vela uses is in [REQUIREMENTS.md](REQUIREMENTS.md); Vela checks every start and says when a model does
not fit.

**Do I need a cable between my PCs?**
No. PCs pair and work together over Wi-Fi or Ethernet. A Thunderbolt 4 or USB4 cable, in the ports marked with the
lightning symbol, makes model copies between two PCs faster; Vela finds it by itself and measures it.

**Can I use more than two PCs?**
Yes, up to 8: the main PC and 7 more. They join over Wi-Fi or Ethernet and run one-PC models, copies, or their own
model in Mixed.

**Can Vela use an external graphics card (eGPU)?**
Yes. An eGPU counts as another graphics card of its PC, and each model's **Graphics card** setting (**Auto**, **All
cards** or one card) says which cards it uses. More graphics memory lets more of a model sit on the cards, which can
make it faster, but the Thunderbolt or USB4 link to an eGPU is much slower than a slot inside a PC, so how much it
helps depends on the model. Vela's speeds are your own runs, so you see what it does on your PC. Details in
[REQUIREMENTS.md](REQUIREMENTS.md).

## Models and speed

**Which models can I run?** The public catalogue lists the models Vela can run once they are downloaded:
Qwen3.8-Flash-Next and its variants, Qwen4-35B-A3B, Qwen3.6-35B-A3B, Ornith-1.5-35B-A3B, Inkling-2-Mini, GLM-5.3-Flash
and NemoChonk-Nano-95B-A7B. Vela checks before each start whether the model fits the PC. BlueOrbit has run some of them
on its own PCs (NVIDIA RTX 40 and 50 series laptop cards, and an RTX 3080 in a Thunderbolt enclosure); a model it has
not run yet carries an **Untested** chip. It should work: please report what you see (**Share this result**, below).

**How fast will it be?**
It depends on the model, the quant and your PC. Vela shows only the speed of your own runs on your PC, with the date
(for example "41.2 tok/s · prompt 812 tok/s · first token 0.84 s (your runs, 14 Dec 2026)"), and "Not measured on this
PC yet" before a model's first answers there. It never shows a speed measured on someone else's PC.

**What are Fast and Accurate?**
Two quality tiers of the same model. Fast is tuned for speed and its answers can differ slightly from the original
model; Accurate is closest to the original model and slower. Most Qwen3.8-Flash-Next models have both, with Fast as
the default; the other models have Accurate only.

**Qwen 4 does not fit my PC's memory. Can its big n-gram table stay on the SSD?**
Not in Vela: Vela counts the whole model files when it checks what fits. Some people run Qwen 4 with llama.cpp by
hand so that the table is read from the SSD as needed ("Engram on SSD"). It is an advanced recipe that BlueOrbit does
not support or measure: user guide, "Advanced and unsupported: Qwen 4's n-gram table on the SSD".

**I already have model files from Strata. Do I download them again?**
No. When Vela finds a model's files from Strata on your PC, it uses them where they are and never changes them.

**Can I trust what the models write?**
Not blindly: answers can be wrong, out of date or unsuitable. Check anything that matters. You are responsible for how
you use the output (Terms of Use, section 7).

## Installing and updating

**Windows says "Windows protected your PC" or "Unknown publisher".**
Vela is free, and BlueOrbit does not buy a code-signing certificate for it, so Windows does not know the publisher.
Click **More info**, then **Run anyway**, only for a file you got from https://github.com/blue0orbit/vela/releases
and checked. On a PC
where Windows 11's Smart App Control is on, Windows may block an app without such a certificate with no **Run anyway**
at all; Vela has not been tried on such a PC yet.

**Smart App Control blocks Vela. Can I install it with a command instead?**
No. Smart App Control checks every program when it starts, however it is started (a double-click, PowerShell, a
command prompt or a script), so a command is blocked the same way. It can also block the engines Vela downloads, which
are mostly unsigned too. The only way is to turn it off: Settings > Privacy & security > Windows Security > App &
browser control > Smart App Control settings > **Off**. On some versions of Windows it cannot be turned back on
without reinstalling Windows, so decide that for yourself. Smart App Control can only be on after a fresh install of
Windows 11, and Windows often turns it off by itself, so most PCs do not have it on.

**How do I know my download is the real one?**
Each release page lists the SHA-256 (a fingerprint) of every file, and so does its `SHA256SUMS.txt`. In PowerShell, run
`Get-FileHash "$env:USERPROFILE\Downloads\BlueOrbitVela-Setup-<version>.exe" -Algorithm SHA256`: the `Hash` it prints
must be the same as the one on the release page (capital or small letters do not matter). If it differs, delete the
file and do not run it. Releases are also signed with BlueOrbit's own key: Vela checks that signature before it
installs an update (user guide, "Updates").

**Do I need administrator rights?**
No. Setup installs for your account by default. An install for all users (with administrator rights) adds the
firewall rule for a cable between your PCs, and a small task that holds the graphics card at a steady speed for the
models that use it (none in this version does).

**Does Vela update itself?**
No, not without you. Vela asks GitHub once a day whether a newer version is on BlueOrbit's releases (sending nothing
about you) and shows it in Settings > Updates; it installs it only when you choose **Update now**, after checking
BlueOrbit's signature. **Check for updates** off: it never asks by itself. You can also install a new version with its
Setup, checked as above.

**Can I let an AI agent install it?**
Yes: [AGENT_INSTALL.md](AGENT_INSTALL.md) (also in Vela's install folder) has every step as a command. Accepting the
Terms of Use and any Windows prompt stay yours.

## Help

**Something does not work.**
See the user guide's "Troubleshooting". Still stuck: write to the contact address in the Terms of Use (section 15),
with your Vela version (**Settings**, **About**) and what the screen said.

**A model worked (or failed) on my PC. Can I tell BlueOrbit?**
Yes: **Share this result** on the Monitor shows the exact text, with no chat, name, address or key in it: your PC's
Windows version, processor, memory and graphics cards, the speeds and the temperatures during the run. Copy it and
email it to the contact address in the Terms of Use, or open it as a prefilled report on BlueOrbit's GitHub page with
your own GitHub account (anyone can read it there). **Save the logs** in the same panel adds the logs as one zip you
attach yourself, after you have looked through it. Vela sends nothing by itself.

**I found a security problem.**
Please report it privately: see [SECURITY.md](../SECURITY.md).
