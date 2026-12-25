# BlueOrbit Vela release notes

What changed in each version, in plain words. 0.0.44 is the first public version. The versions before it were test
releases on BlueOrbit's own PCs (0.0.23, 0.0.41 and 0.0.43 were each prepared as the first public version but not
published), and some of their notes describe presets, such as two-PC splits and DeepSeek, that only ran there.
Install the same version on every PC you use together (user guide, "Updates").

Speed figures below say where they come from: "measured in Vela", or "in BlueOrbit's research tests" (not yet measured
in Vela). Vela itself shows only the speeds of your own runs on your PC.

## 0.0.44 (25 Dec 2026)

Vela runs big open AI models on your own Windows PC, on BlueOrbit's own fast engines. This version brings our own
engine to NemoChonk, picks your fastest graphics card by itself, and guards your PC's memory better.

Every speed below was measured on BlueOrbit's two laptops. Each one says which card, which model and what it was
compared with. Your speeds will differ.

### Highlights

- **Qwen 4 on an 8 GB laptop card.** Qwen4-35B-A3B (UD-IQ3_XXS) runs on an RTX 5070 Laptop 8 GB at its full 32K
  context: 85 tokens a second in chat, 135 on code edits. Seppia v0.8.2, a fast new engine we test against, cannot
  open this model on this card at all.
- **NemoChonk on our own engine.** NemoChonk-Nano-95B-A7B (MXFP4) now runs on BlueOrbit's engine on NVIDIA RTX 30 and
  40 cards. On an RTX 3080 20 GB it writes as fast as Seppia v0.8.2 (x1.01) and reads a 4,000-token prompt 5.6 times as
  fast (1,321-1,356 against 228-239 tokens a second).
- **NemoChonk Q4_K_M on our own engine too (RTX 3080 20 GB).** In BlueOrbit's research tests it wrote 62-76 tokens a
  second against llama.cpp's 32-44, read a 4,000-token prompt at 180-220 tokens a second against 129, and started in
  25 seconds instead of 53-56, at equal quality (the token-by-token check against the reference was inside its own
  repeat's noise). Its llama.cpp setup, the one with pictures, stays beside it.
- **Up to 364 tokens a second.** Qwen 4 (UD-IQ3_XXS) writes agent-style code edits at up to 364 tokens a second on one
  RTX 3080 20 GB (363.2 and 364.0 in two starts).
- **Your fastest card, picked for you.** On a laptop with an eGPU, Auto now runs each model on its faster card. On our
  laptop, Qwen 4 writes 2.4 times as fast that way: 202 tokens a second on the RTX 3080 eGPU, against 84 on the
  laptop's own RTX 5070 Laptop.
- **Quick follow-ups for agents.** On an RTX 4090 Laptop, Qwen 4's first token after an agent's follow-up came 1.2 times
  as fast as Seppia v0.8.2's (0.46 against 0.55 seconds). Both scored 38 of 60 on our quality test.

### What's new

- **NemoChonk on BlueOrbit's engine.** NemoChonk-Nano-95B-A7B MXFP4 runs on our engine (based on Project Maya v1.2.35)
  on RTX 30 and 40 cards, on the main PC and a second PC. Each card gets its own settings. Look-ahead drafting is on
  where we measured it faster, with no quality loss (RTX 4090 and RTX 3080 class). Cards we have not measured use the
  settings of the nearest card we did measure, and say so. If the model does not fit, Vela says why and offers the
  llama.cpp backup. (The live check on the main PC's RTX 4090 Laptop passed on 23 Dec. The second PC's RTX 3080 run was
  covered by the same code path and was not run on its own; a clean public install was not run before this build.)
- **NemoChonk Q4_K_M on BlueOrbit's engine (RTX 3080 20 GB).** NemoChonk-Nano-95B-A7B Q4_K_M now runs on our own build
  of Maya's NemoChonk engine on a 20 GB RTX 3080 alone, without pictures: 62-76 tokens a second writing and 180-220
  reading a 4,000-token prompt against llama.cpp's 32-44 and 129 (BlueOrbit's research tests), 25 seconds to start
  against 53-56. A chat with a picture, and every other card, keeps the model's llama.cpp setup, which stays beside
  it; on that preset Vela says so in one line and offers the llama.cpp setup.
- **Fast return to recent conversations (Maya NemoChonk).** NemoChonk on our engine keeps up to four recent
  conversations in memory, on by default (Settings > Storage turns it off, per PC). Going back to a kept 4,000-token
  conversation starts in 0.08-0.09 seconds instead of 2.7-3.4, and the answers are identical (BlueOrbit's research
  tests on an RTX 3080). It is counted in the RAM rule, so it never takes memory you asked Vela to leave free, and it
  is off for a start when less than about 0.4 GB fits.
- **Auto picks your fastest card.** On a PC with more than one graphics card, Auto runs a model on the card we measured
  fastest. Where we have no figure, it takes the card that holds most of the model, keeping 1 GiB free on the card that
  drives your screen.
- **A new model panel.** Picture cards under "One PC" and "Both PCs". A Start bar that stays on screen. A "Recommended"
  badge. The licence note is one line now, not a big box.
- **Get more models lists the whole catalogue.** Models already on your PCs show too, with a green dot.
- **Copy to another PC** now works for a model Vela reads where it already is on your disk. A copy that cannot start
  yet is shown greyed out, with the reason.
- **Share this result** now adds your PC's details, the run's figures and the logs, in a tidy report. It is built to
  leave out anything that could identify you. Nothing is sent unless you send it.
- **"Running on llama.cpp (backup engine, slower)."** When a model runs on the llama.cpp backup instead of our engine,
  Vela now says so everywhere, with the reason. You can also start llama.cpp yourself with "Start with llama.cpp
  instead".
- **Install and update from the command line,** straight from the GitHub release, with the same signature check as
  Update now.
- **Windows Defender, one click.** Vela can ask Windows Defender to skip its models folder. On our laptop, Defender used
  up to 14 processor cores right after a 64 GB model loaded. The speed gain is not measured yet. You click once and
  approve once. It is never done silently. (BlueOrbit's first public-candidate install hit a bug in the command-line
  helper and was fixed; on the next build one click, one approval and one read-back passed, and Windows Defender then
  skipped the models folder.)
- **GLM-5.3-Flash's two-PC split (BlueOrbit's own PCs): 2 GiB kept free on the display card, faster CPU lanes.** The
  split front now keeps at least 2,048 MiB free on the card that drives the screen at the default setting (1,352
  before), so a long conversation's burst of expert swaps no longer dips under 1 GiB (in our research tests a
  q60-style workload took the card down to 670 MiB free at 1,511; at 2,048 the least was 1,908). The back's CPU lane
  uses 16 threads instead of the engine's own 8 (+5.1 % writing; the 60-question quality test: 58/60 both ways), and
  one-PC GLM uses 27 threads on our i9-13900HX instead of 24 (writing +2.1 %, prompts equal).
- **Removed:** Qwen3.8-Flash-Next Cyber-Frost.

### Faster

- **NemoChonk on an RTX 4090 Laptop 16 GB:** 60.3 tokens a second with 1.5 GB kept free (one start), against 43.3 for
  the best llama.cpp setup we measured (x1.39). It reads a 4,000-token prompt 1.88 times as fast as llama.cpp's default
  setup (1,174 against 626). Look-ahead drafting, new in 0.0.44 on this card, adds x1.13 writing and x1.15 prompt
  reading, with no quality loss.
- **NemoChonk on an RTX 3080 20 GB:** level with Seppia v0.8.2 on writing, 5.6 times as fast on a cold 4,000-token
  prompt.
- **Laptop + eGPU, Auto on the faster card** (our laptop: RTX 5070 Laptop 8 GB + RTX 3080 20 GB):
  - Qwen 4 (UD-IQ3_XXS): 202 against 84 tokens a second (x2.4).
  - Qwen3.6-35B-A3B (UD-Q4_K_XL): 92.9 against 53.3 (x1.74); 8K prompts x1.35.
  - Inkling-2-Mini (SQ-20): 54.6 against 28.6 (x1.91).
  - Ornith-1.5 (Q4_K_M): 96.0 against 68.4 (x1.40). Long prompts read 20 % slower over the eGPU link.
  - Qwen3.8-Flash-Next (IQ3_XXS) Fast: 111-123 against 38.9 (about x3).
  - Qwen3.8-Flash-Next (IQ3_XXS) Accurate: Auto now runs it on the RTX 3080 (in BlueOrbit's research tests the 5070
    decoded 35.8 tokens a second with 1 GB kept free on it, the 3080 37.0).
- **The llama.cpp backup is quicker too.** NemoChonk MXFP4 on llama.cpp reads prompts 1.37 times as fast (443 against
  324 tokens a second on a 1,220-token test, same text). NemoChonk Q4_K_M on llama.cpp drafts on 16-24 GB cards: x1.12
  (43.3 against 38.7).
- **Qwen 4 through Vela on an RTX 4090 Laptop:** 119.6-126.8 tokens a second, reading prompts at 3,080-3,149.
  Measured on 0.0.43's engine and settings, which 0.0.44 keeps. (A full re-measure of every model family on this
  build was not run.)

### Fixed

- A request sent right after a model says "ready" no longer fails while Vela restarts the engine after its warm-up
  check. It waits, up to 240 seconds.
- The warm-up check no longer restarts a healthy engine just because the PC was busy.
- A model started right after another one stopped is no longer sized from memory the old one had not handed back yet.
  (One case: 17 GiB instead of 56.)
- GLM-5.3-Flash saves its conversations in Vela's own run folder, which every user can write to.
- GLM's label now says "too small" on a card that cannot hold it (it needs about 9 GB).
- On a PC with an eGPU, the fit check counts your desktop only on the card that drives the screen. The eGPU can hold
  more.
- Each PC keeps its own "keep free on the display card" setting at the start.
- NemoChonk's room on the display card now follows that setting too (it was fixed at 1 GiB).
- A two-PC split is no longer refused when the cable measures just under 10 Gbit/s. (Our Thunderbolt cable read 10.30
  once and 9.91 the next time.) The floor is now 5 Gbit/s, and Vela tests the cable by itself 2 seconds after pairing.

### Safety

- **Your RAM stays yours.** The llama.cpp backup now runs under a hard memory cap, sized by "Leave free memory (RAM)"
  (8 GB by default). Before, 0.0.42's own NemoChonk Q4_K_M backup once left only 1,970 MiB free on our 80 GB laptop
  (with a build running beside it). (Our speed check: writing the same, prompts a little faster.)
- **GLM leaves more RAM free: 10 GB on one card at the default setting.** GLM's RAM headroom now follows "Leave free
  memory", on by default; on two cards the engine keeps its own 17 GB free, as before. Before, free RAM fell to
  5,722 MiB with the engine's own 6 GB setting. (Measured in our research runs on one card: the RAM floor held, least
  9,165 and 9,365 MiB free; GLM's writing speed was unchanged within our noise.)
- **Your screen's graphics memory.** Vela now counts the share the graphics driver keeps for itself (227-328 MiB on our
  cards). Its free-memory checks and the Monitor's bars now match what is really free.
  Models on that card keep up to about 0.3 GB more of it free than before, so some run a little slower there; cards
  that drive no screen (an eGPU) are used fully, as before.
- **Measured beside Seppia:** while reading a long prompt, Seppia v0.8.2 took our laptop's free RAM down to about 4 GB
  (NemoChonk MXFP4, RTX 3080). Our engine, in the runs between Seppia's, kept about 36 GB free.

### Not in this version yet

- **One model across two PCs on public PCs.** No public split ships in 0.0.44: neither GLM-5.3-Flash's planned split
  nor Qwen3.8-Flash-Next's (UD-Q5_K_XL) passed its checks in time (GLM's quality checks did not settle: its
  long-prompt checks failed to start; Qwen3.8's token checks differed from start to start on the split, and its peer
  mode ran out of memory at load on the second PC). The hand-tuned two-PC splits are for BlueOrbit's own PCs. Qwen 4,
  Qwen 3.6, Ornith, Inkling, NemoChonk and DeepSeek have no split at all.
  - If a GLM split ships later: Start can say only "Starting..." for up to 30 seconds after a fresh pairing, while the
    cable test runs. After Vela learns a split point, you cannot pin the default point 24 by hand. GLM's text differs
    from start to start on a split.
- **DeepSeek on public PCs.** The one-PC presets that read Vela's own copy of the model are held back: the engine
  build's identity check passed, but the one-PC speed comparison and a clean install start were not run, and its
  server component is not on the public component release in 0.0.44. DeepSeek stays on BlueOrbit's own PCs, and it
  has no public split.
- **Qwen3.8-Flash-Next's own presets on Vela's copy of the model** (four IQ3_XXS forms and two UD-Q5_K_XL forms): held
  back. The comparison with our presets of record passed for the IQ3_XXS forms on the second PC (RTX 5070 Laptop +
  RTX 3080 eGPU) and for the UD-Q5 one-PC forms, not yet on the main PC (RTX 4090 Laptop) for IQ3_XXS. These presets
  keep reading the model where it already is, as before.
- **Qwen 4 on a newer Strata engine (0.1.89 with DFlash2 drafting).** Not in this version: the drafting quality check
  did not settle and the prompt path was slower on the RTX 4090 Laptop. 0.0.44 keeps the Strata 0.1.77 engine.
- **Strata's short side requests (chat titles and the like) freeing a long conversation.** The presets now pass the
  engine's parking minimum, but our live check did not get a valid run before this build, so the fix is not claimed
  here yet.
- **Two-PC splits on public PCs and the network.** A split's engine ports are allowed only on the cable link, when you
  click Allow; no public split ships in 0.0.44 to use it.
- **8 GB cards:**
  - Qwen3.6 on an 8 GB card alone reads prompts on the processor: about 305 tokens a second on an RTX 5070 Laptop. A
    fix is planned for 0.0.45.
  - GLM-5.3-Flash does not start on an 8 GB card. It needs about 9 GB.
- **NemoChonk:**
  - Q4_K_M on our engine runs on a 20 GB RTX 3080 only; every other card keeps llama.cpp for it. On an RTX 50 card
    (5070 Laptop, 8 GB) our engine's start with this preset was not checked yet: expect llama.cpp's start to be the
    safe choice there.
  - On a PC with 32 GB of RAM, the llama.cpp backup gets only a 4,096-token context. Our own engine there may read
    prompts slowly; the 32 GB test did not finish, so which engine runs there is unchanged.
  - RTX 20 cards and older use llama.cpp.
  - On some CPUs, NemoChonk could write 4-11 % faster with fewer CPU threads. We measured one CPU only, so nothing
    changes in this version.
- **Laptop + eGPU on llama.cpp:** the backup still uses a small cache (2,349 MiB) across the two cards.
- **Qwen 4 on PCs with less than 48 GB of RAM** starts on llama.cpp, at about 0.4 times our engine's speed. (Our
  small-RAM test of the Strata engine was not run.)
- **Qwen 4 against Seppia v0.8.2 on an RTX 4090 Laptop:** we are behind on code (x0.67), code edits (x0.63) and long
  prompts (x0.74) with this version's engine.
- **Qwen 4 and Qwen 3.8 keep the conversation in a compact 8-bit form.** It scores the same on our 60-question test,
  but answers are not word for word the same as full precision. (A lossless form was timed in our research tests: no
  faster; its quality check did not run, so the setting stays.)
- **Ornith-1.5 Q4_K_M** reads prompts slowly on one card. (A prompt fix was tried and did not pass our quality check.)
- **Inkling-2-Mini:** Maya's Inkling engine reads prompts 1.7 times as fast on an RTX 3080. Ours writes 1.5 times as
  fast at full 32K context. With a shorter context or a lossy 8-bit memory, Maya's engine also writes 1.67 times as
  fast. It is not in this version.
- **Inkling 2 Mini presets made for a second PC** do not keep 1 GB free on a display card yet. Their engine sizes its
  own memory use, "Leave free on the display card" does not change it, and on an 8 GB laptop card it left about 0.3 GB
  free in BlueOrbit's research tests. On a PC with an eGPU, Auto runs them on the eGPU; on a PC whose only graphics
  card drives the screen, expect the screen to have less graphics memory while one of them runs.
- **Repeatable GLM:** GLM's answers can differ from one start to the next, even on one PC.
- **Windows Defender:** the automatic skip is not in this version (Windows Defender blocked Vela's setup helper). The
  one-click skip above is. You can also add Vela's models folder in Windows Security yourself.
- **Hardware:** measured on two laptops only (RTX 4090 Laptop 16 GB; RTX 5070 Laptop 8 GB + RTX 3080 20 GB eGPU). Other
  NVIDIA cards use the nearest measured settings. AMD, Intel and the processor alone are untested. Windows only.
- **No code-signing certificate yet:** Windows may warn before Setup runs.
- **A small slowdown:** the dashboard's placement list loads about 25 ms slower than in 0.0.42 (x1.036). A fix is
  planned.

### How we measured

- Two laptops, Windows 11, NVIDIA driver 616.56. Temperature 0 unless a line says otherwise.
- "Writing" is tokens a second from the first to the last token of an answer. "Reading" is tokens a second over the
  prompt. "First token" is the wait before the answer starts.
- On the card that drives a laptop's screen, every launch figure kept at least 1 GiB of graphics memory free.
- Quality: our 60-question test, and a token-by-token check against the setting we already ship.
- Seppia v0.8.2: the same model file and prompts, on the same laptop, its own recommended settings.
- Vela shows only your own runs' speeds, on your PC.

## 0.0.43 (22 Dec 2026)

Vela's engines include Project Maya's work: Mistral 5 Nano engine by Peasant Smith / Project Maya -
https://github.com/mw00/project-maya.

- **Licence: the BlueOrbit Vela License (BUSL-1.1).** Vela is now free for personal use, academic teaching and
  research, evaluating and testing at any size, and commercial use by people and organisations under USD 1,000,000 of
  Total Finances (the highest of yearly revenue, all funding raised and yearly budget, counted with their group). An
  organisation at or above that, and anyone offering Vela or its models to others as a hosted API or service, needs a
  commercial licence from BlueOrbit; using Vela inside your own product is free under USD 1,000,000. Sharing Vela is allowed as the License says, and each version
  becomes Apache-2.0 four years after BlueOrbit first publishes it. Each model keeps its own licence, and some models
  do not allow commercial use. Terms of Use 1.2 (the License follows its section 14), and `LICENSE.txt` in the install
  folder.

- **Calmer screens.** One small loader beside its text everywhere (the old one could stretch across the whole page),
  and quiet placeholder rows while a list loads. No animation runs for ever: the Overview chart no longer redraws while
  nothing changes, busy animations pause while the window is hidden or not in front, and Settings > Animations Off (or
  Windows' reduced motion) stops them all.
- **Tokens used, hour by hour.** On Overview, Today shows a bar per hour and 7 days a bar per day; pointing at a bar
  (or focusing it with the keyboard) shows its tokens, prompt and generated parts, requests and top apps.
- **About** credits the Strata engines (MIT) beside Project Maya, links the License, and has a "Follow BlueOrbit on X"
  link (it opens x.com and sends nothing).
- **DeepSeek-V4.1-Flash-1017** is now named with its number everywhere, and its card says it is the older checkpoint.
- **Polish:** the second PC's join page shows its own ID (the one Devices asks you to compare) and no more broken
  numbers; one Stop button and one Revoke wording everywhere; "Your PCs are healthy" when nothing needs a look; Theme
  and Animations both say "Follow Windows"; Settings' "Monitor and logs" is now "Live figures and logs"; lighter
  sidebar drawing.
- **Privacy Policy 1.2** describes the About links. Terms of Use 1.2 carry the new License.
- **Engines and speeds are unchanged from 0.0.42** (every preset starts its engine with the same settings).
- **Not in this version yet:** splitting one model across two PCs (no model has a public split preset), DeepSeek, and
  NemoChonk on BlueOrbit's faster engine (it runs on llama.cpp here). They are being tested for the next version.

## 0.0.42 (22 Dec 2026)

Fixes from a review of the dashboard and of calibration: a second PC gets its own engine parts, **Start** downloads
only what it runs, plainer words throughout, and pictures can be turned off for llama.cpp presets. Vela's own engines
always come before llama.cpp, GLM's tool calls are fixed, and on RTX 50 cards Inkling and the NVFP4 Qwen models use the same maths as on other NVIDIA cards. Update every PC you
pair to 0.0.42: Vela refuses a start across different versions.

Vela's engines include Project Maya's work: Mistral 5 Nano engine by Peasant Smith / Project Maya -
https://github.com/mw00/project-maya.

- **Download:** `BlueOrbitVela-Setup-0.0.42.exe`, for Windows 10 or 11, 64-bit. As for 0.0.41, Setup is not signed
  with a code-signing certificate: check its SHA-256 against the release page (and its `SHA256SUMS.txt`) first, then
  click **More info**, **Run anyway**. A PC with 0.0.41 can also update from **Settings**, **Updates**.
- **Vela's own engines come first.** On a PC where Vela's own engines run, a model's own-engine preset is now
  always the default before its llama.cpp preset, even when llama.cpp was measured first or faster on this kind of PC.
  llama.cpp is the default only where no own preset runs: every own preset failed on this kind of PC, does not fit
  this PC, is not built for its graphics card, or the model has none. Qwen 4 on a PC with less than 46 GB of memory
  still starts with llama.cpp, as in 0.0.41. The **Engine** row still shows each engine's speed from your own runs and
  marks the fastest, and you can still choose llama.cpp.
- **Qwen 4 on Strata q4-lite: context up to 1,048,576 tokens.** Its settings offered at most 32,768 tokens;
  they now list every length up to the model's own 1,048,576, and a length this PC's graphics card cannot hold is
  shown with the sentence that says why. The default stays 32,768 and starts exactly as before; a longer length is
  your choice, marked "Not tested here".
- **NemoChonk-Nano-95B-A7B MXFP4 drafts on llama.cpp**, with the model's MTP drafter, as Q4_K_M does, where
  the graphics cards have room for it (llama.cpp's CUDA 12 build beside a cache of the model's experts of at least
  17,200 MiB: about 29 GB of graphics memory). In BlueOrbit's research tests on a PC with an RTX 4090 Laptop GPU and an
  RTX 3080, both cards (llama.cpp b13559's CUDA 13 build; Vela ships its CUDA 12.4 build), drafting wrote 38 % and
  81 % faster in two test cases (64.6 and 74.4 tokens a second, against 46.8 and 41.2), with the same greedy text; not
  measured in Vela yet. Where the drafter does not fit, and on AMD, Intel or the processor alone, it starts without
  it, and the model's settings now say why (before, only Vela's log did). The MXFP4 download grows by the drafter's
  3.53 GB, to 58.7 GB in three files.
- **GLM-5.3-Flash's server: tool calls fixed** (and Qwen3.8-Flash-Next Cyber-Frost's, which runs on the same server).
  A request whose tool has a malformed or missing name now gets a clear error (HTTP 400, "each tool needs a name")
  instead of a dropped connection; a tool call where GLM leaves out the end of one argument no longer runs the rest of
  the call into that argument; and reloading a model's context stops the engine properly before it starts again. The
  fixes are Project Maya's own (upstream #1749, #1751, #1959). In BlueOrbit's test on an RTX 3080 (with BlueOrbit's other GLM engine build) the answers were otherwise identical (60 of 60 test prompts, 23 of 23 tool-call turns) at the
  same speed.
- **On RTX 50 cards, Inkling and the NVFP4 Qwen models now use the same maths as on every other NVIDIA card.** On an RTX 50 series card,
  the Strata engine turns on faster paths by itself. For Inkling-2-Mini on an RTX 5090 or RTX 5060 Ti 16 GB that path
  gave wrong answers in Strata's own tests, and for Qwen3.8-Flash-Next NVFP4 it reads prompts with less precise maths.
  Every Inkling and NVFP4 preset now keeps the maths it runs on every other NVIDIA card. On an RTX 5070 Laptop GPU
  Inkling's answers were the same, word for word, at the same speed; on other cards nothing changes.
- **A second PC gets its own engine parts.** When a model on the second PC lacks an engine part (a component, such as
  a llama.cpp build), the main PC now says where to get it: "On <PC>, open BlueOrbit Vela and press Get beside
  <component> under Components". The second PC's own window has a new **Components** card that lists what its models
  lack, each with **Get**. Before, the main PC said "Press Start" for a part Start cannot fetch on another PC, and
  named the main PC's folder.
- **Start downloads only what it starts.** A model that runs on Vela's own engine no longer downloads llama.cpp first
  because the model's other preset uses it (Qwen 4 UD-IQ3_XXS on Strata q4-lite fetched about 800 MB of llama.cpp
  before it started, and failed with no internet; Inkling the same). **Start**, the Run screen and the first run now
  fetch only the parts of the presets they start.
- **The picker says what it checked.** "It fits. Every check passed." now shows only when Vela worked out the memory,
  graphics memory or context for that start. Otherwise it says "It can start. Checked: the files, the disk and one
  model per PC. Its memory and graphics memory are not worked out before it starts." A model with no Fast preset for
  the chosen placement says where its Fast preset runs, or that its settings offer the engine's own Fast mode, not
  measured on this PC yet.
- **Pictures Off for llama.cpp presets that read pictures** (Qwen 4's and NemoChonk's llama.cpp presets): the model's
  settings now offer **Pictures**: Off, or the preset's own picture reader. Off starts the model without its picture
  reader (text only); the preset's own setting starts exactly as measured. Vela's own engines keep their picture
  reader on, as before.
- **A chosen graphics card gets its own limits.** On a PC with more than one card, a model whose **Graphics card** you
  chose now gets that card's own longest context, prompt-chunk choices and picture-reader choice (before, the card the
  preset names). Under **Auto** nothing changes.
- **Plainer words.** Models are named by their catalogue names everywhere (no more "Nemochonk-Nano-95b-Mxfp4"), PCs by
  their own names (not "Second PC"), graphics cards by the size they are sold as (an RTX 5070 Laptop reads 8 GB and an
  RTX 3080 20 GB, as on Devices), and each model's engine label names the engine its presets run here (Inkling:
  strata-inkling; Qwen 4: Strata q4-lite). Setup's engine line no longer calls a part Vela fetched "missing", and every
  components sentence says "1 component" or "N components". A paired PC's memory-test line names that PC.
- **Share this result** now opens a prefilled report on GitHub where this build names its repository; otherwise it
  says to email the text to the contact address in the Terms of Use. In 0.0.41 its link never appeared.
- **API keys:** when the browser cannot copy a new key, Vela revokes it and, if the revoke fails, now says the key
  still works and to revoke it in **Settings**, **API keys** (before, it said "revoked" either way).
- **Settings, Models** no longer shows "Serve fronts without the Python server (direct mode)", which did nothing in
  this release.
- **Components install as one file where they share one:** a licence text two components carry word for word is now
  one file on the disk, like any other identical file (it was stored twice).
- **The offline components package** (for a PC without internet) now carries only what the public build's presets
  use, and it is checked before release for personal data, keys and private network addresses: BlueOrbit's own files
  in full, other publishers' files (each pinned by SHA-256 to the publisher's own download) by name and place.
- **Graphics cards in a new order are not a new PC.** An eGPU that Windows lists before the laptop's own card after a
  replug, or `nvidia-smi` that does not answer, no longer counts as a hardware change (no new memory test, never "no
  graphics card"). A start that measured its graphics-memory margin measures it again only when the cards it runs on
  change: plugging or unplugging an eGPU the start does not use changes nothing.
- **Calibration** (`blueorbit calibrate`, for you, an app or an AI agent):
  - the results file (`blueorbit calibrate --json`, `GET /api/calibration`) now lists each preset's speed from Vela's
    own runs on each PC connected (the median of its last 20 whole answers of 64 tokens or more), and what Vela learned
    on each PC: drive read speeds, the context that fitted each preset on each card, and the PC's "Leave free"
    settings;
  - `blueorbit calibrate --propose` and the proposal check keep each PC's own "Leave free" settings and refuse a
    proposal whose memory Windows' paging file could not hand out;
  - `blueorbit calibrate --measure` run while Vela runs no longer writes over Vela's own results, and Vela does not
    measure the same figure again;
  - automatic tuning stays off in this version: a hand-saved `calibration.auto` no longer turns it on in this build. No
    model's start changes.

**Known limits:** as in 0.0.41, with one change: NemoChonk MXFP4 now drafts on llama.cpp where the graphics cards have
room (above). Because a CUDA 12 start counts the drafter's 3.5 GB with the model's files, on a PC whose memory
is near the edge MXFP4's llama.cpp preset can start with a shorter default context than in 0.0.41.

## 0.0.41 (22 Dec 2026)

The first public version of BlueOrbit Vela: a free Windows app (for personal, non-commercial use) that runs open AI
language models on your own PC, and on several of your PCs together. One Setup installs the app, with no administrator
rights. Vela then downloads only what this PC needs: the model you pick, from its publisher on Hugging Face, and the
engine and runtime that fit this PC's graphics, each from its official source. Every file is checked before it is
used. Your chats stay on your PCs, and Vela sends nothing to BlueOrbit.

Vela's engines include Project Maya's work: Mistral 5 Nano engine by Peasant Smith / Project Maya -
https://github.com/mw00/project-maya.

- **Download:** `BlueOrbitVela-Setup-0.0.41.exe`, for Windows 10 or 11, 64-bit, on an Intel or AMD processor. Setup is
  not signed with a code-signing certificate, so Windows may say "Windows protected your PC" or "Unknown publisher".
  Check the file first: in PowerShell, `Get-FileHash <the file> -Algorithm SHA256` must print the SHA-256 the release
  page (and its `SHA256SUMS.txt`) lists for it. Then click **More info**, **Run anyway**. Vela's updates and
  BlueOrbit's own engine files are checked against BlueOrbit's own signature and their SHA-256 before they are used.
- **What runs your models**, picked by Vela from this PC's graphics:
  - an NVIDIA RTX 20 series card or newer, with driver 580 or newer: Vela's own engines (Strata's official engines for
    Qwen 3.8, Qwen 4, Qwen3.6, Ornith and Inkling; BlueOrbit's build of the GLM engine, on RTX 40 and 50 series cards
    only), and llama.cpp for the models they do not run;
  - an older NVIDIA card or driver: llama.cpp b13559, CUDA 12.4 build;
  - AMD or Intel graphics: llama.cpp b13559, Vulkan build;
  - no graphics llama.cpp can use: llama.cpp on the processor alone (slow).

  A preset whose engine is not built for this PC's graphics card is not offered on it, and Vela says why.
- **Models.** The public catalogue lists only models that run once they are downloaded: 46 of the catalogue's 92, in
  these families: Qwen3.8-Flash-Next (with its Coder, Gyro, Swift 1.5, NVFP4, Cyber-Frost and abliterated variants),
  Qwen4-35B-A3B, Qwen3.6-35B-A3B, Ornith-1.5-35B-A3B, Inkling-2-Mini, GLM-5.3-Flash and, new since 0.0.23,
  NemoChonk-Nano-95B-A7B. Each model shows its licence and its size before it downloads; the "abliterated" ones (their
  safety filters removed by the people who published them) also show a warning. The first model Vela offers fits the
  PC's memory: from Inkling-2-Mini (about 12 GB to download) on a 16 GB PC up.
- **NemoChonk-Nano-95B-A7B** (new), Mistral's 95-billion-parameter mixture-of-experts model under the Mistral 5
  Ecosystem Open-Weight License. It reads text and pictures, on one PC, with llama.cpp, in two sizes:
  - **Q4_K_M** (64.4 GB: the model in two parts, its picture reader and its MTP drafter): llama.cpp drafts with the
    model's own MTP head. Drafting does not change a greedy answer (the same text in BlueOrbit's research tests).
    Measured in Vela on 21 Dec, on a BlueOrbit test PC with an RTX 4090 Laptop GPU (16 GB) and an RTX 3080 (20 GB) in a
    Thunderbolt enclosure, both cards, 80 GB of memory: about 55 tokens a second writing a 384-token answer (greedy), a
    3,800-token prompt read in about 7.4 seconds, and both test pictures answered right. Without drafting (0.0.38) the
    same PC wrote 39 tokens a second and took 13.2 seconds for that prompt.
  - **MXFP4** (55.2 GB: the model and its picture reader) runs without drafting in this version, so it writes more
    slowly than Q4_K_M.
  - **What it needs:** on a PC with a graphics card, about 60 GB of memory free when it starts (it keeps the model's
    experts in memory and fills the graphics cards with a cache of them), so in practice a PC with more than 64 GB.
    Vela checks this before it starts and says so in one sentence. Without a usable graphics card it runs on the
    processor alone, slowly.
- **Several graphics cards in one PC**, an external one (eGPU) included: each model's settings have **Graphics card**
  (Auto, All cards, or one card). A start on several cards that fails before it is ready starts again on fewer cards by
  itself, and a card you chose that is no longer there runs as Auto.
- **How much each PC keeps free** (**Settings**, **Models**, from the next start): **Leave free on the display card**
  (1 GB by default), **Leave extra free on the other graphics cards** (0 by default, so an eGPU or second card is
  filled), and **Leave free memory for Windows and your apps** (8 GB by default, 4 to 32 GB; its note says which
  engines follow it).
- **More than one PC**, up to 8: pair them with a six-digit code, then run a whole model on any of them, a copy of one
  model on several (each request goes to the copy that finishes first), or a different model on each (Mixed). Chats
  and model copies between your PCs over Wi-Fi or Ethernet are encrypted. A Thunderbolt 4 or USB4 cable between the
  main PC and the second PC makes copies faster; it is not needed otherwise in this version (see "Known limits").
- **Add a model you already have:** **Add a model from this PC…** takes a GGUF file or a folder. Vela checks it like a
  download, runs it with llama.cpp, and can prepare it for its own engines on this PC. Model files you already have
  from Strata are used where they are, never changed.
- **Pictures:** Qwen 4, Qwen 3.8, Inkling-2-Mini (new since 0.0.23) and NemoChonk read pictures; Ornith and Qwen3.6
  with **Pictures: Auto** in the model's settings. Up to 4 pictures a message. A picture given as a web link is
  refused, so no engine fetches anything from the internet.
- **Speeds are your own:** Vela shows a model's speed only from your own runs on this PC ("Not measured on this PC
  yet" until then), with the date. The speeds on this page say where they come from.
- **Updates:** Vela asks GitHub once a day whether a newer version is published (it sends nothing about you), shows it
  in **Settings**, **Updates**, and installs it only when you click **Update now**, after checking BlueOrbit's
  signature. **Check for updates** turns the daily check off. Use the same version on every PC you pair.
- **Your keys at rest** (each PC's identity key and your API keys) are sealed with Windows' data protection using this
  PC's key, so a copy of Vela's data folder holds no key that works. Turn on BitLocker or device encryption too
  (SECURITY.md, "Keys at rest").

**What changed since 0.0.23** (the last version described here), in short:

- New: NemoChonk-Nano-95B-A7B (above). llama.cpp moves from build b13098 to b13559, which runs NemoChonk and drafts
  with its MTP head (the same official Windows builds: CUDA 12.4 and Vulkan); an older llama.cpp build Vela installed
  shows in **Settings**, **Components** with **Remove**.
- New: several graphics cards and eGPUs, the three "Leave free" settings, **Add a model from this PC…**, speeds from
  your own runs, an **Untested** chip on models BlueOrbit has not run, and a **Tokens used** card on the Monitor
  (today's tokens by app, each app by the name of its API key).
- New: **Move models…** (**Settings**, **Folders**) moves Vela's models to another drive, checking every file's
  SHA-256 before the old copies go. A first model that does not fit on the data folder's drive goes to the fastest
  drive with room, and a download that does not fit says so in one sentence with one action. Each model says where its
  files are, and Vela warns when a model is read from a slow drive.
- **Start gets a missing engine part first, then starts:** on the main PC, a model whose engine part (a component, for
  example a newer llama.cpp build) is not there yet no longer holds **Start** back. The check says "Start gets
  <component> first.", and **Start** downloads and checks that part, then starts the model.
- Better: a request over a model's **Requests at once** waits up to 2 minutes for a free slot instead of failing. The
  second PC has a **Start BlueOrbit Vela Node with Windows** switch. A model whose component is missing says so by
  name. A model's settings open for its llama.cpp presets too.
- Safer: keys at rest sealed (above). The model-file check accepts the picture markers of Mistral's newer chat
  templates, in their exact form only; everything else it refused before, it still refuses.

**Known limits**

- **No model splits over two PCs in this version.** Vela can split a model across two PCs joined by the cable, but no
  model has a public split preset yet, so **Split** is greyed out. Every model here runs on one PC.
- **DeepSeek-V4.1-Flash is not in this version.**
- **Vela's own NemoChonk engine is not in this version**: NemoChonk runs with llama.cpp on every PC.
- **GLM-5.3-Flash** (and Qwen3.8-Flash-Next Cyber-Frost, which runs on GLM's engine) needs an NVIDIA RTX 40 or 50
  series card: a 16 GB card and 64 GB of memory is supported (an estimate); 48 GB of memory or more is allowed, not
  tested, and may be much slower; an 8 GB card is too small. GLM reads text only.
- **Remember long conversations** is not offered by any model in this version.
- **Tested only on BlueOrbit's own PCs** (an RTX 4090 Laptop GPU, an RTX 5070 Laptop GPU, and an RTX 3080 in a
  Thunderbolt enclosure), not yet on a PC of someone else's. The llama.cpp paths for older NVIDIA cards, AMD, Intel and
  the processor alone are covered by tests but have not run on such a PC. A model BlueOrbit has not run carries an
  **Untested** chip: it should work; please report what you see (**Share this result** on the Monitor gives you the
  text to send).
- **Share on your network** (a phone or another device as a chat screen) is not encrypted yet: use it only on a home
  network you trust.
- **Smart App Control:** on a PC where it is on, Windows may block Setup and the engines with no **Run anyway** (FAQ).
- Qwen 4 now and then puts a stray English or Chinese word into an answer, whatever the engine.

## 0.0.23 (9 Dec 2026)

- **Context past the tested length.** For every model whose memory use per token Vela knows (DeepSeek, GLM, Qwen 3.8
  and Qwen 4), the context can go past the length it was measured at, up to the model's own limit (1,048,576 tokens
  for DeepSeek, GLM and Qwen 4), when each PC's memory has room for it. Such a length is marked "Not tested here".
  Measured in Vela: DeepSeek at 524,288 tokens over two PCs read a 303,000-token prompt in about 5 minutes, found
  every fact hidden in it (6 of 6 over two runs). At 1,048,576 it starts on both PCs; a prompt that long is not tested
  yet.
- **Qwen 4 on Strata q4-lite.** For four of Qwen4-35B-A3B's sizes (UD-IQ3_XXS, UD-IQ4_XS, UD-Q4_K_XL, UD-Q5_K_XL),
  Vela adds a preset with Strata q4-lite 0.1.77, Strata's official engine for Qwen 4, beside the llama.cpp one. It runs
  with Strata v0.2.29's server, which fixes empty answers when the model wrote a code fence right after its thinking,
  and Qwen's updated drafter of 7 Dec. It is the default on a PC with an NVIDIA RTX 20 series card or newer, a driver
  580 or newer and 48 GB of memory or more; every other PC uses llama.cpp, and llama.cpp stays a choice beside Strata.
  It reads pictures too, with the same picture file. Its answers are not word for word llama.cpp's (another engine).
  - **Disk:** the Strata path needs about 17 GB more than llama.cpp (Strata's own copy of the model's first part), and
    at the model's first prepare it downloads a 1.7 GB drafter.
  - **Not known yet:** cards under 8 GB and PCs under about 32 GB of memory are not tested, and Vela cannot yet tell
    before the model's download whether the Strata path fits.
  - **A known quirk of the model itself:** now and then it puts a stray English or Chinese word into an answer,
    whatever the engine or size.
- **Easy mode.** A first run now starts in Easy mode: this PC becomes the main PC, you accept the first model's licence,
  and the model starts by itself when it is ready and Chat opens. Easy shows Chat, Models and Settings only. A PC that
  was already set up keeps the full dashboard, and **Settings** switches between Easy and Advanced (the step-by-step
  setup).
- **Every model file is checked before use.** When a model is downloaded, copied from your other PC, or started, Vela
  reads its file headers and refuses a file that hides data, whose sizes do not add up, or whose chat template holds a
  command, a web address or another file. It says why in one sentence. A refused download or copy is set aside, never
  deleted; a refused file already on the PC stays where it is and the model is not started. The check remembers each
  file, so it adds a fraction of a second to a model's first start. Vela also refuses any llama.cpp build older than
  b8146.
- **GLM-5.3-Flash reads text only in 0.0.23.** Its picture reader is not in this version.
- **GLM-5.3-Flash on a fixed engine build, every preset.** A prompt stopped while it was being read no longer leaks
  into the next one (#1335; GLM only): in BlueOrbit's test the old build leaked in 4 of 8 tries, the new one in none of
  8. The Fast split's answers are otherwise the same (bit-identical in BlueOrbit's tests, on one PC and split over
  two); GLM on one PC and the Accurate splits move from an older build. GLM decode about 1.17x stock Maya 1.2.7 on an
  RTX 4090 Laptop GPU in BlueOrbit's tests; prompt reading the same.
- **DeepSeek-V4.1-Flash, Fast tier, reads pictures over two PCs**, on a new engine build with DeepSeek's own vision
  tower: 2 of 2 picture questions right in BlueOrbit's tests. It answers text exactly as before (16 of 16 test prompts
  identical). Both PCs need DeepSeek's picture
  files: about 1 GB each (the download they are made from is removed once they are checked; a copy over the cable
  sends them as they are, checked on the other PC). DeepSeek's
  Accurate tier reads text only.
- **DeepSeek-V4.1-Flash, both tiers, on fixed engine builds.** Two upstream Maya fixes are in: a rare router case that
  could crash the engine on the graphics card is now handled (#1114), and long prompts read from RAM no longer risk
  a stall (#1382; upstream reports stalls of about two minutes). Answers are unchanged (16 of 16 test prompts
  identical on both PCs, for each tier).
- **GLM-5.3-Flash and DeepSeek-V4.1-Flash: two requests at once right after a start both answer.** Before, one of
  two requests sent at the same moment to a model that had just started could fail with a server error; Vela's GLM
  and DeepSeek servers now carry upstream Maya's fix for it (#1466). Answers are unchanged.
- **Qwen 3.8's picture reader on the processor** now starts only with the first picture and stops after two minutes
  without one, so a chat with text only never runs it. The first picture takes about a second longer; writing speed is
  unchanged.
- **Monitor for more PCs.** From three PCs up, each PC gets one compact line, every link shows its kind and speed, and
  graphics cards show by name; the status bar folds to three PCs and "+N". Vela's wording now says up to 8 PCs, and that
  a model split over two PCs uses the main and the second PC.
- **The settings drawer** is wider, with sub-sections, one help line per setting and a **More** section.
- **Engine choice.** When a model runs on two engines (Qwen 4: Strata or llama.cpp), Easy uses the default; Advanced
  shows each engine with its speed on this kind of PC where one was measured, and which one is the fallback.
- **Settings, Components** shows one summary line and a short list of groups instead of 45 rows.
- **The public build lists only the models it can run:** 43 of the catalogue's 78. The others need a preset Vela does
  not have yet.
- **What was tested in Vela.** Started and answered in Vela on BlueOrbit's two laptops (an RTX 4090 Laptop GPU with
  16 GB and an RTX 5070 Laptop GPU with 8 GB, 9 and 10 Dec): Qwen4-35B-A3B UD-IQ3_XXS on Strata q4-lite on the 8 GB card,
  pictures included; Inkling-2-Mini UD-Q4_K_XL on strata-inkling and on llama.cpp on the 8 GB card; Ornith-1.5-35B-A3B
  Q4_K_M and Qwen3.6-35B-A3B UD-Q4_K_XL on Vela's own engine on both cards (on the 8 GB card with the longest context
  its engine found room for, 65,536 and 16,384 tokens); Qwen3.8-Flash-Next Cyber-Frost Q5_K_M on the GLM engine on the
  16 GB card with 80 GB of memory. Every other preset was labelled "Not tested yet" in Vela.
- **Where it was checked.** Vela 0.0.23's release check has passed on BlueOrbit's own laptops (NVIDIA RTX 40 and 50
  series laptop cards) only, not yet on a PC of someone else's.
- **API keys, said plainly.** **Settings** and **Connect other apps** now say that Vela keeps the full key on this PC,
  protected by Windows file permissions, and that it is not encrypted yet (see SECURITY.md).
- **GLM-5.3-Flash on other PCs.** GLM-5.3-Flash (Maya-XS, IQ1_S, a 73.4 GB download) is offered on any PC that
  fits it, on BlueOrbit's own build of its engine: a PC with a 16 GB NVIDIA card and 64 GB of memory is supported (an
  estimate); one with 48 GB or more is allowed, not tested yet, and may be much slower; an 8 GB card is too small.
  Vela checks before the download and says why in one sentence. Before the first start it makes the model's pack
  once, beside the model.
- **llama.cpp updated to build b13098** (from b12977). Vela 0.0.23 ships the official llama.cpp build b13098, which
  includes two upstream fixes: #33802 (a heap overflow reachable from a request to llama.cpp's server) and #33777 (a
  server abort after a failed step). The same kind of official Windows builds as before: CUDA 12.4 for NVIDIA cards,
  Vulkan for AMD and Intel graphics (which also runs the processor-only path). An older llama.cpp build Vela installed
  shows in **Settings**, **Components** as no longer needed, with **Remove**.

## 0.0.22 (4 Dec 2026)

- **Qwen4-35B-A3B on its first day.** Qwen's new model (it reads pictures too) is in the catalogue in five sizes from
  unsloth, each with its picture file: UD-IQ3_XXS (29.6 GB), UD-IQ4_XS (32.9 GB), UD-Q4_K_XL (37.1 GB), UD-Q5_K_XL
  (44.1 GB) and Q8_0 (60.9 GB). It runs on one PC with llama.cpp, on every kind of PC (NVIDIA, AMD or Intel
  graphics, or the processor alone), at the Accurate tier, one request at a time, with a context of 4K to 32K tokens
  depending on the memory the PC has left. Measured in Vela on 4 Dec: UD-IQ3_XXS on an NVIDIA laptop, downloaded and
  checked through Vela, was ready 15 seconds after Start and got 4 of 4 test answers right, one of them about a
  picture. The other sizes and the other kinds of PC are not tested yet. A known quirk of the model itself: now and
  then it puts a stray English or Chinese word into an answer, whatever the engine or size.
- **llama.cpp updated to build b12977** (from b12907): the official Windows builds, CUDA 12.4 for NVIDIA cards and
  Vulkan for AMD and Intel graphics (which also runs the processor-only path). It is the first build that runs Qwen 4.
  Every file is pinned and checked before use. An older llama.cpp build Vela installed shows in **Settings**,
  **Components** as no longer needed, with **Remove**.

## 0.0.21 (4 Dec 2026)

- **Qwen3.8-Flash-Next split over two PCs**: its engine is rebuilt from the same source in a neutral folder, so it
  carries no trace of the PC it was built on. Its answers are unchanged (checked token for token on 9 of 9 test prompts
  in BlueOrbit's research tests).
- **The memory test runs by itself**: Vela measures this PC's memory once, at its first start, and again only after a
  hardware or driver change.
- **Speeds measured in Vela** (3 Dec, 9 answers of 300 tokens each): DeepSeek-V4.1-Flash, Fast tier, on its rebuilt
  engine: 39.9 tokens a second (median; 37.9 to 44.1). GLM-5.3-Flash, Fast split: 40.4 tokens a second.

## 0.0.20 (3 Dec 2026)

- **DeepSeek-V4.1-Flash (Fast tier) and GLM-5.3-Flash (Fast split)**: their engines are rebuilt from the same source in
  a neutral folder, so they carry no trace of the PC they were built on. Their answers are unchanged (checked token for
  token in BlueOrbit's research tests).
- **GLM-5.3-Flash safety net**: when Windows refuses the memory GLM asks to keep locked in RAM, Vela starts that part
  once more with less, and otherwise stops with one plain sentence that says why.
- **Vela learns your PC's memory**: it reads the memory modules and how they sit on the memory channels.
  `blueorbit calibrate --measure` measures how fast the memory reads, and `blueorbit calibrate --json` (or
  `GET /api/calibration`) gives the results as one file that you, an app or an AI agent can read. Nothing is sent.
- **Faster memory (optional)**: on a PC where it can help, **Settings** offers "Lock pages in memory", off by default.
  Windows asks an administrator to approve it, and it works after you sign out of Windows and in again. The
  uninstaller takes it back.

## 0.0.19 (3 Dec 2026)

- **Update checks**: once BlueOrbit publishes its releases on GitHub, Vela asks GitHub once a day whether a newer
  signed version is there, sending nothing about you. **Settings**, **Updates** shows it, and Vela installs it only
  when you choose **Update now**. With **Check for updates** off, Vela never asks by itself. Until the releases are
  published, nothing is asked and Settings says so.
- **Terms of Use and Privacy Notice, version 1.0**: the final texts (no longer drafts). The Terms now say what the
  daily update check does (it asks GitHub for a newer signed release, sends nothing about you beyond what any web
  request carries, can be turned off, and installs only when you choose Update now), and they name no country's law.
- **Models whose safety filters were removed** ("abliterated" in their names): their warning now also shows on the Run
  screen before **Start**. BlueOrbit did not make or change them, they may write harmful or false content, and you are
  responsible for how you use them.
- **If Windows warns you**: Setup has no code-signing certificate, so Windows may say "Windows protected your PC". The
  README, FAQ and user guide say what to do and how to check a download's SHA-256 first; the FAQ says what Smart App
  Control does.
- **The second PC's background node never runs as administrator**: in an install for all users it did, so Vela
  refused to start some one-PC models there. It now drops those rights itself.
- **Components go only into Vela's own data folder**, and **Start** fetches exactly what the model's plan lists.
- **Qwen3.8-Flash-Next UD-Q5 split**: one preset, Accurate, at 51.5 tokens a second measured in Vela. The second
  preset, whose start could fail, is retired.
- **GLM-5.3-Flash, Fast split**: a newer engine build, about 17% faster in BlueOrbit's research tests (35.6 to 40.8
  tokens a second) with its quality checks passed. GLM is still offered only on the hardware it was measured on.

## 0.0.18 (2 Dec 2026)

- **DeepSeek-V4.1-Flash, Fast tier**: moves to a newer engine build that runs part of its attention on the graphics
  card's tensor cores (about 5% faster in BlueOrbit's research tests, 42.8 to 44.8 tokens a second; its answers passed
  the research quality and arithmetic checks). The Accurate tier is unchanged.
- **Install without starting**: `blueorbit install --no-start` (Setup's `/NOSTART`) installs and registers everything
  as usual but starts nothing now; Vela starts at the next sign-in or when you open it. Useful when a PC's graphics
  card must stay free during an update.
- **Save a support bundle** (**Settings**, **Support bundle**): one zip in your Downloads folder with Vela's version,
  your kind of PC, its components and the end of its logs, with your PC's and your Windows names, your user folder,
  sign-in tokens and keys taken out. Nothing is sent: you choose whether to attach it to an email or a report.
- **Plainer words for everyone**: Settings notes, command output and the documents no longer use internal references;
  new documents: requirements, FAQ, security policy and these release notes. Speed claims say where they come from.

## 0.0.17 (2 Dec 2026)

- **Monitor shows the last prompt read**: a prompt read in under a second never showed the "Reading the prompt"
  panel. The Monitor now keeps a slim line from the newest finished request, for example "Last prompt: 627 tokens read
  in 0.51 s", with the context bar. In Chat, a short prompt's reading bar is drawn before the answer.
- **Share this result on the Monitor**: beside each running model's Stop, and for the model that last stopped.
- **DeepSeek**: a faster engine option was tested and held back until an arithmetic check settled it; answers are
  unchanged in this version.

## 0.0.16 (2 Dec 2026)

- **DeepSeek-V4.1-Flash, Fast tier** runs a newer engine build: after you stop an answer halfway, the next message
  reuses the conversation instead of reading it all again, and the model loads the same way at every start. Its
  answers are unchanged (checked token for token in BlueOrbit's research tests).
- **Inkling-2-Mini**: llama.cpp's newer build cannot load the older Inkling-2-Mini UD-Q4_K_XL file (an earlier upload
  of that model), so Vela no longer offers llama.cpp for that file; on NVIDIA it runs on its own fast engine,
  strata-inkling.
- **Components**: a PC that runs engines from its own engine folders now gets a component it is missing, named and
  fetched from its official source into those folders, instead of a start that is refused without saying why.

## 0.0.15 (2 Dec 2026)

- **Components on demand, from their official sources.** Setup now installs the app only. What a model needs on your
  PC (its engine, NVIDIA's CUDA runtime, Python and its packages) is fetched when you choose that model, each from its
  official source (NVIDIA, GitHub, python.org, PyPI; BlueOrbit's own engines from BlueOrbit's release), and every file
  is checked against a SHA-256 pinned in the release. A PC downloads only what it uses: from about 38 MB (AMD, Intel or
  processor only) to about 1.2 GB (an NVIDIA PC that runs every model). The offline package installs them with no
  download, and `INSTALL-COMMAND.txt` installs Vela with one checked command.
- **Which presets are tested**: beside each preset Vela says "Tested on this kind of PC", "Tested on other hardware
  only", "Not tested yet" or "Failed on this kind of PC".
- **The fastest engine is the default**: each model starts on the fastest preset measured on your kind of PC; with
  nothing measured, Vela's own engines come first and llama.cpp is the fallback.
- **Inkling-2-Mini** runs on every PC: with llama.cpp, and on NVIDIA cards with its own fast engine, strata-inkling.
- **llama.cpp updated** to build b12907: it loads the newer Inkling-2-Mini files and brings tokenizer, tool-call and
  grammar fixes (a malformed request could hang or crash the local server).
- **Reading a long prompt**: Monitor and Chat show how far the model has read a long prompt and the time left, and how
  much of the context window is filled.
- **Remember long conversations** (Qwen3.8-Flash-Next IQ3_XXS on one PC, off by default): a long prompt sent again,
  also after a restart, is answered in seconds instead of being read again. It keeps up to 12 GiB of conversations on
  disk by default.
- **Share this result**: after a run, a panel shows the exact text of its result (no chat, names or addresses) for you
  to copy and send to BlueOrbit if you want. Vela sends nothing by itself.
- **GLM-5.3-Flash** is offered only on the kind of hardware it was measured on, until an engine fix it needs is ported.
- The Qwen3.8-Flash-Next UD-Q5 split starts without an engine start-up option that could overrun on some starts.

## 0.0.14 (1 Dec 2026)

- **Encrypted chats and copies between your PCs off the cable**: over Wi-Fi or Ethernet, chats with a model on another
  of your PCs and model copies to it now travel through an encrypted tunnel between the paired PCs. Over the cable
  nothing changes. A PC with an older version gets the old route, and Vela says so.
- **No prepare step for llama.cpp models**: a PC that runs a model only with llama.cpp shows it Ready right after the
  download.
- **Engine settings filled in on each PC**: engine configurations that named one PC's folders are now templates that
  each PC fills in with its own folders.
- **Starts on a clean Windows**: Vela no longer needs the Visual C++ Redistributable.
