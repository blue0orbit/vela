# Installing BlueOrbit Vela with an AI agent

For an AI agent (Claude Code or another) that a person asked to install and set up BlueOrbit Vela on their Windows
PCs: the main PC (the dashboard, it leads) and, if they have more, a second PC (it runs models for the main PC and
joins it over the network, or over a Thunderbolt or USB4 cable). Most steps below are one command that prints one JSON
object and ends with an exit code. Run each on the PC it names, in a normal PowerShell window (not "as administrator")
unless the step says otherwise. This file is in the install folder (beside `blueorbit.exe`) and in every full release
folder (`<release>\BlueOrbit\AGENT_INSTALL.md`).

## What only the person can do

Stop and ask the person for these; never try to get around them:

- **Accepting the Terms of Use**. Installing Vela means accepting its Terms of Use
  (`<rel>\BlueOrbit\TERMS.txt`); its Privacy Notice (`PRIVACY.txt` beside it) says what Vela does with information.
  Setup's licence page asks the person, but `install` runs Setup silently, so no page shows: **`--yes` is the person's
  acceptance**. Before you pass it, show the person both files (or tell them where they are and what they say in
  short: free for personal, academic and evaluation use, and for commercial use under USD 1,000,000 of Total
  Finances; larger organisations and hosted services need a commercial licence from BlueOrbit; nothing is sent to
  BlueOrbit), and pass `--yes` only after they say they accept. Never accept for them. The same holds for Setup's
  `/VERYSILENT` (step 1a): it skips the licence page, so run it only after the person accepts; if they have not read
  the Terms yet, start Setup without the silent switches so that its licence page shows them and asks.
- **Administrator rights (UAC)** for an install for all users (`--all-users`): the person opens PowerShell with "Run as
  administrator" and runs the command there. `install` never asks Windows for elevation itself: without it, it stops
  with exit 3. The default, per user, needs none.
- **The firewall on a per-user PC**. An install for all users adds Vela's firewall rule for the cable by itself
  (Setup's box "Let your two PCs reach each other over the cable", ticked by `install` too): only blueorbit.exe, only
  wired adapters, only the cable's addresses, on any network category, and Vela still admits only the PC you pair.
  A per-user install cannot: there the dashboard (or the second PC's join page) shows the button "Allow BlueOrbit
  Vela to use the cable" while the rule is missing, and the person approves its one Windows prompt.
- **The cable network's category.** Windows often puts a direct cable on **Public**. With Vela's rule that no longer
  matters. Changing it to Private stays the person's choice; `install` never changes it.
- **The Windows Firewall prompt** that may appear at the first start of Vela: the person answers it. `install` never
  answers it.
- Anything else Windows shows on screen (SmartScreen, a password prompt) is the person's to answer.

## The rules every command keeps

- **Exit codes** (the same for `install`, `update`, `status` and `pair`): `0` done (also "already installed", "already
  paired", "nothing to update"); `1` refused, a check failed (a changed release, an older version, a wrong pairing
  code); `2` bad input or source (a typo, no release there, GitHub does not answer, nothing running here to ask); `3`
  needs the person (administrator rights, a model is running); `4` the step failed (Setup ended with an error, the
  result did not check out, the other PC did not answer).
- **JSON** (`--json`): exactly one object on stdout, always with `command`, `ok` and `exit`. When `ok` is false it also
  has `error_kind` (`refused`, `bad-input`, `needs-human`, `failed` or `setup-failed`) and `error`, one plain sentence
  to show the person. A failed `install` also always has `outcome` (`not-installed`: nothing changed;
  `setup-failed`: Setup was to run or ran) and `message` (the same sentence), and each Setup run keeps its own log
  (`BlueOrbitVela-install-<version>-<pid>.log`, `-2` for a second run). If the old copy is still ending, `install`
  waits up to 30 s and runs Setup once more by itself; save the JSON of a failed run, it says what happened.
- **No secrets.** No command prints a key, a token or a cookie. Only `pair --code` prints the pairing code, and only to
  a console or to a program reading its output, never into a file (`> file` is refused). Do not write the code into
  files or logs yourself.
- **Only BlueOrbit's sources.** Take Vela from BlueOrbit's GitHub releases
  (https://github.com/blue0orbit/vela/releases), from a full release folder the person gives you (a USB stick, a
  copied folder), from an address on their private network (`http://192.168.1.20:8899/rel/`), or from the install
  command BlueOrbit gives the person (`INSTALL-COMMAND.txt`, below). Do not host or redistribute Vela yourself: install
  only what BlueOrbit published (offering Vela to others as a hosted service needs a commercial licence, Terms of Use
  section 3). Vela itself downloads only models (Hugging Face) and the components a model needs on this PC from
  their official sources (`PRIVACY.txt` lists every address), never anything else.
- **Never pipe a download into execution**. No `irm ... | iex`, no `iex (iwr ...)`, no
  `[scriptblock]::Create(...)` of downloaded text, no downloaded `.ps1` run. Download to a file, compare its SHA-256
  with the one you were given (`Get-FileHash -Algorithm SHA256`), delete it and stop when they differ, and only then
  run it. Every command in this guide works that way.

## 1. Get Vela onto each PC

Two ways, each checked before anything runs:

- **BlueOrbit's GitHub release** (the public way): https://github.com/blue0orbit/vela/releases/latest holds
  `BlueOrbitVela-Setup-<version>.exe`, `SHA256SUMS.txt` (every file's SHA-256), `release-manifest.json` with its
  `.sig` (BlueOrbit's signature; the manifest pins the Setup's size and SHA-256, and those of the two texts next), and
  `TERMS.txt` and `PRIVACY.txt` (from releases after 0.0.43): show the person both before they accept. On a PC with nothing of Vela yet,
  install from it with step 1a (BlueOrbit's signature checked) or 1b (the SHA-256 list only); on a PC that already has
  a `blueorbit.exe`, step 1c. Then go on with step 4.
- **A full release folder** BlueOrbit gave the person: then steps 2 and 3, where `install` also checks BlueOrbit's
  signature and every file.

### 1a. Install from the GitHub release, BlueOrbit's signature checked (a PC with nothing installed)

On each PC, paste these six lines into Windows PowerShell (not as administrator) at once. They download the Latest
release's `release-manifest.json` and its `.sig` into `%TEMP%\BlueOrbitVela-github`, check the signature with
Windows' own `ssh-keygen -Y verify` against BlueOrbit's release key written into them, read the version and the
Setup's SHA-256 from the signed manifest, download that Setup and compare its SHA-256. Nothing runs here; a failed
step prints `Not checked: ...` and deletes the download.

```
$ProgressPreference = 'SilentlyContinue'; $r = 'https://github.com/blue0orbit/vela/releases'; $t = Join-Path $env:TEMP 'BlueOrbitVela-github'; $f = $null; $k = Join-Path $env:SystemRoot 'System32\OpenSSH\ssh-keygen.exe'; $ok = Test-Path -LiteralPath $k; if (-not $ok) { Write-Host 'Not checked: the Windows OpenSSH Client (ssh-keygen.exe) is not on this PC. Add it in Settings, System, Optional features, or use step 1b.' }
if ($ok) { Remove-Item -LiteralPath $t -Recurse -Force -ErrorAction SilentlyContinue; $null = New-Item -ItemType Directory -Path $t; try { Invoke-WebRequest -UseBasicParsing -Uri "$r/latest/download/release-manifest.json" -OutFile "$t\release-manifest.json"; Invoke-WebRequest -UseBasicParsing -Uri "$r/latest/download/release-manifest.json.sig" -OutFile "$t\release-manifest.json.sig" } catch { $ok = $false; Write-Host "Not checked: the download failed: $($_.Exception.Message)" } }
if ($ok) { [IO.File]::WriteAllText("$t\allowed_signers", 'blueorbit-release namespaces="blueorbit-update" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILRxOgvMXCM+yd2IKvC4w9k6cZMproRaqRP0FKM9cG0U' + [char]10); $i = New-Object Diagnostics.ProcessStartInfo; $i.FileName = $k; $i.Arguments = '-Y verify -f allowed_signers -I blueorbit-release -n blueorbit-update -s release-manifest.json.sig'; $i.WorkingDirectory = $t; $i.UseShellExecute = $false; $i.RedirectStandardInput = $true; $e = $null; try { if ([Console]::InputEncoding.GetPreamble().Length -gt 0) { $e = [Console]::InputEncoding; [Console]::InputEncoding = New-Object Text.UTF8Encoding($false) } } catch { $e = $null }; try { $s = [Diagnostics.Process]::Start($i) } finally { if ($e) { try { [Console]::InputEncoding = $e } catch { } } }; $y = [IO.File]::ReadAllBytes("$t\release-manifest.json"); $s.StandardInput.BaseStream.Write($y, 0, $y.Length); $s.StandardInput.Close(); if (-not $s.WaitForExit(60000)) { try { $s.Kill() } catch { }; $ok = $false } elseif ($s.ExitCode -ne 0) { $ok = $false }; if (-not $ok) { Write-Host 'Not checked: release-manifest.json is NOT signed with the BlueOrbit release key. Do not install it.' } }
if ($ok) { $m = [IO.File]::ReadAllText("$t\release-manifest.json") | ConvertFrom-Json; $v = [string]$m.version; $e = @($m.files | Where-Object { $_.path -eq "installer/BlueOrbitVela-Setup-$v.exe" }); if ($v -notmatch '^\d+\.\d+\.\d+$' -or $e.Count -ne 1) { $ok = $false; Write-Host 'Not checked: the signed manifest names no BlueOrbit Vela Setup.' } else { $h = [string]$e[0].sha256; $f = Join-Path $t "BlueOrbitVela-Setup-$v.exe"; Write-Host "Signed by BlueOrbit: BlueOrbit Vela $v" } }
if ($ok) { try { Invoke-WebRequest -UseBasicParsing -Uri "$r/download/v$v/BlueOrbitVela-Setup-$v.exe" -OutFile $f } catch { Write-Host "The download failed: $($_.Exception.Message)" }; if (-not (Test-Path -LiteralPath $f) -or (Get-FileHash -LiteralPath $f -Algorithm SHA256).Hash -ne $h) { $ok = $false; Remove-Item -LiteralPath $f -Force -ErrorAction SilentlyContinue; Write-Host "Not checked: the download failed, or its SHA-256 is not the signed one of BlueOrbit Vela $v Setup (deleted)." } else { Write-Host "Setup checked (BlueOrbit's signature, then its SHA-256): $f" } }
```

What it proves: `release-manifest.json` was signed with BlueOrbit's release key, fingerprint
`SHA256:32sXf34oIG3UXNSI2mnHhaF5N50yRjgDpcHGmfcMWqk` (the key built into every `blueorbit.exe`, and installed as
`update\update_ed25519.pub`), and the Setup is byte for byte the one it pins. It is only as good as the copy of this
guide the key came from: take it from a Vela install folder or a copy the person trusts, not from a page anyone could
change together with the release. It installs the release GitHub marks Latest; Vela's own update checks after that only
ever go forward. Then, only after the person has accepted the Terms of Use (above), run that checked Setup silently for
this account (no administrator prompt), as the main PC, with components on demand, in the same window:

```
if ($ok) { $p = Start-Process -FilePath $f -ArgumentList '/VERYSILENT', '/SUPPRESSMSGBOXES', '/NORESTART', '/CURRENTUSER', '/BOCOMPONENTS=auto' -Wait -PassThru; $p.ExitCode; Remove-Item -LiteralPath $t -Recurse -Force -ErrorAction SilentlyContinue }
```

`0` is installed. On the second PC (and every PC after it) add `'/ROLE=second'`; `'/NOSTART'` installs and registers
everything but starts nothing now. A silent Setup opens no dashboard or pairing page at its end. For all users, the
person runs the same with `/ALLUSERS` instead of `/CURRENTUSER` in their own "Run as administrator" window. Then check:

```
& "$env:LOCALAPPDATA\Programs\BlueOrbit\blueorbit.exe" status --json
```

(for all users: `C:\Program Files\BlueOrbit\blueorbit.exe`). It shows
`"installed":{...,"version":"<version>","mode":"per-user"}` and the `role`. Go on with step 4 (start), 5 (check), 6
(pair). Later versions: "Updating later" below.

### 1b. The short check (the SHA-256 list only)

Without the OpenSSH Client (step 1a says so), compare the Setup with the release page's `SHA256SUMS.txt` instead.
That list comes from the same page as the Setup, so it shows the download arrived whole, not that BlueOrbit signed it:
prefer 1a. Nothing runs unless they match:

```
$v = (Invoke-RestMethod https://api.github.com/repos/blue0orbit/vela/releases/latest).tag_name.TrimStart('v')
$d = "$env:USERPROFILE\Downloads"; $f = "$d\BlueOrbitVela-Setup-$v.exe"
$base = "https://github.com/blue0orbit/vela/releases/download/v$v"
Invoke-WebRequest -UseBasicParsing "$base/BlueOrbitVela-Setup-$v.exe" -OutFile $f
Invoke-WebRequest -UseBasicParsing "$base/SHA256SUMS.txt" -OutFile "$d\BlueOrbitVela-SHA256SUMS-$v.txt"
$want = @(Get-Content "$d\BlueOrbitVela-SHA256SUMS-$v.txt" | Where-Object { $_ -like "*  BlueOrbitVela-Setup-$v.exe" }) -replace '\s.*$', ''
$got = (Get-FileHash $f -Algorithm SHA256).Hash; $t = Join-Path $env:TEMP 'BlueOrbitVela-github'
if ($want.Count -ne 1 -or $got -ne $want[0]) { Remove-Item $f; $ok = $false; "MISMATCH: deleted, do not run it" } else { $ok = $true; "SHA-256 OK: $got" }
```

Then the same Setup line as in 1a (after the person accepts the Terms of Use). Vela checks BlueOrbit's own signature
for every update it installs later.

### 1c. A PC that already has `blueorbit.exe`: `install --github`

From a `blueorbit.exe` outside the folder it installs into (a release folder's copy, another install), `install` takes
BlueOrbit's newest GitHub release itself:

```
& "<that blueorbit.exe>" install --github --role main --yes --json; $LASTEXITCODE
```

It checks the release's signed manifest against the key built into that `blueorbit.exe` (as Vela's "Update now"
does), compares its version with the one installed (the same: `"outcome":"already-installed"`, no download, Setup does
not run; older: refused, exit 1, unless `--allow-downgrade`), and only after the person's yes downloads the Setup into
`%TEMP%\BlueOrbitVela-downloads\github-<version>\`, checks its size and SHA-256 against the signed manifest, runs it
silently and checks the installed `VERSION`, every app file and the role, as in step 2 (the same JSON, the same flags:
`--role second`, `--all-users`, `--no-start`, `--components`). It downloads the release's `TERMS.txt` and
`PRIVACY.txt` into the same folder, each checked against the signed manifest, and the report (`terms: ...`) and the
question name that `TERMS.txt`: show it to the person before you pass `--yes`. (A release without them, 0.0.43 and
older: the `TERMS.txt` beside that `blueorbit.exe` when it is byte for byte the release's, else the Terms inside its
Setup, which its licence page shows when it runs without `/VERYSILENT`.) Run from the install folder's own
`blueorbit.exe` it refuses (exit 2: it cannot wait for the Setup that replaces it); there, `update --github` updates it.

### A full release folder

A release folder holds `release-manifest.json`, `release-manifest.json.sig`, `BlueOrbit\` and
`installer\BlueOrbitVela-Setup-<version>.exe`, and nothing else. Copy the whole folder to each PC (for example to
`%USERPROFILE%\Downloads\BlueOrbitVela-<version>`; below `<rel>`). Do not add or change any file in it: the check
refuses a release with one file more or one byte changed.

The release installs the app only. The components a model needs on a PC (its engine, the CUDA runtime, Python
and its packages) come later, on demand. To install them without the internet, copy the offline package folder
`BlueOrbitVela-components-<version>` (`components.json` and `blobs\`) beside the release folder (in the same parent
folder): `install` then takes it by itself (`--components auto`, below). Do not change any file in it either.

Only `INSTALL-COMMAND.txt` and no release folder? See "The command install" below.

## 2. Install on the main PC (from a release folder)

Run the release's own copy of `blueorbit.exe` (never the installed one: Setup replaces that folder):

```
& "<rel>\BlueOrbit\blueorbit.exe" install --from "<rel>" --role main --yes --json; $LASTEXITCODE
```

It checks the release exactly as `blueorbit update` does (the signature against the key built into Vela, every
file's SHA-256, nothing extra, the version), runs the release's Setup silently for this account
(`%LOCALAPPDATA%\Programs\BlueOrbit`), waits, and checks the installed `VERSION` and every file. Expected (one line;
shortened here):

```json
{"command":"install","ok":true,"exit":0,"outcome":"installed","version":"<version>","previous":null,
 "install_dir":"C:\\Users\\<you>\\AppData\\Local\\Programs\\BlueOrbit","data_dir":"C:\\Users\\<you>\\AppData\\Local\\BlueOrbit",
 "mode":"per-user","role":"main","test":false,"signer":"SHA256:32sXf34oIG3UXNSI2mnHhaF5N50yRjgDpcHGmfcMWqk",
 "files":158,"exe_sha256":"...","setup_exit":0,"setup_log":"C:\\Users\\<you>\\AppData\\Local\\Temp\\BlueOrbitVela-install-<version>-4242.log",
 "started":false,"no_start":false,"message":"Installed BlueOrbit Vela <version> for this account in ... as the main PC.","checks":[{"mark":"pass","line":"signature: ..."}]}
```

Running it again is safe: `"outcome":"already-installed"`, exit 0, and Setup does not run. Without `--yes` it asks on
a console (the question names `TERMS.txt`: answering yes accepts the terms) and, with `--json` or no console, refuses
with exit 2. With `--yes` the report has the line `terms: accepted (--yes): ...`. For all users add `--all-users` (Program Files and
`%ProgramData%\BlueOrbit`; the person's elevated window, above). `--allow-downgrade` installs an older release over a
newer one.

**Components**: `--components auto|none|<offline package folder>` says what `install` does about them (it
passes Setup `/BOCOMPONENTS=` the same word). `auto`, the default, installs the offline package found beside the
release folder (`BlueOrbitVela-components-<version>`), only the components this PC's class and `--role` need, each file
checked against the SHA-256 the catalogue pins; with no package there it installs none now, and Vela fetches them
when a model needs them. `none` installs none. A folder installs from that package. On a PC that already has its own
`vela-engines` and `vela-baselines` folders (BlueOrbit's test PCs), nothing is fetched or installed (`managed: false`
below).

A refusal looks like this (a file was added to the release):

```json
{"command":"install","ok":false,"exit":1,"outcome":"not-installed","error_kind":"refused","error":"The release is NOT verified (1 problem(s)); do not install it. Nothing was installed.","message":"The release is NOT verified (1 problem(s)); do not install it. Nothing was installed.","checks":[...,{"mark":"fail","line":"file not in the manifest: BlueOrbit/extra.dll"}]}
```

## 3. Install on the second PC (from a release folder)

The same, with `--role second`:

```
& "<rel>\BlueOrbit\blueorbit.exe" install --from "<rel>" --role second --yes --json; $LASTEXITCODE
```

Expected: as above with `"role":"second"`. On the second PC Setup also registers the logon task "BlueOrbit Vela
Node", so the node starts when the person signs in (Setup's own default there). For all users (`--all-users`) that
task runs the node in the background from startup and Setup starts it at once: then `"started":true`.

**Leaving Vela stopped**: add `--no-start` to install or update without starting anything now, for example on a
PC whose GPU is busy with someone else's work (the node's listeners and its power request would disturb it):

```
& "<rel>\BlueOrbit\blueorbit.exe" install --from "<rel>" --role second --all-users --yes --json --no-start; $LASTEXITCODE
```

Everything installs and registers exactly as without it (the node task and its startup and logon triggers, the
clocks task, the firewall rule, the Start-menu entries); Setup gets `/NOSTART` and runs no task, opens no app and
starts no icon. The JSON has `"started":false,"no_start":true`, the report the line `start: nothing now
(--no-start: ...)`, and `message` ends with "Installed; not started now (--no-start): it starts at the next sign-in or
when you open BlueOrbit Vela." Vela then starts at the next startup or sign-in, or when the person opens it (step 4).

## 4. Start Vela on both PCs

On each PC, from the install folder (`$i = "$env:LOCALAPPDATA\Programs\BlueOrbit"`), with the output sent to a file
(the launcher's started program keeps a pipe open):

```
cmd /c "`"$i\BlueOrbit.cmd`" --two-pcs --no-browser > `"$env:TEMP\vela-launch.txt`" 2>&1"
```

The main PC then runs the head, the second PC the node, both on port base 50054. If the first start brings a Windows
Firewall prompt, it is the person's (above).

## 5. Check both PCs

```
& "$i\blueorbit.exe" status --json
```

Expected on the second PC before pairing (shortened):

```json
{"command":"status","ok":true,"exit":0,"installed":{"path":"...","version":"<version>","mode":"per-user"},"role":"second",
 "running":[{"as":"node","port_base":50054,"pid":1234,"answers":true,"address":"http://127.0.0.1:50054/"}],
 "paired":[],"nearby":[],"pairing":{"offering":true,"expires_s":280,"tries_left":3},
 "cable":{"this_pc":[{"adapter":"Ethernet 2","address":"169.254.77.1","kind":"thunderbolt","category":"public"}],"links":[...]},
 "models":[{"id":"...","ready":false,"files_ready":0,"files_total":3}],"runs":[],"notes":[]}
```

`"category":"public"` alone is fine. Stop and ask the person only when the main PC's dashboard (or the second
PC's join page) shows the button "Allow BlueOrbit Vela to use the cable": its firewall rule is missing there (a
per-user install), and the button's one Windows prompt is the person's. `status` never shows the pairing code.

## 6. Pair the two PCs

On the second PC, the code its page shows (valid about 5 minutes, 3 tries):

```
& "$i\blueorbit.exe" pair --code --json
```
```json
{"command":"pair","ok":true,"exit":0,"paired":false,"this_pc":{"id":"<node id>","name":"<this PC's name>","slot":"second"},"code":"123456","expires_s":281,"tries_left":3,"message":"..."}
```

On the main PC, the same thing as the dashboard's Pair button (it waits up to `--wait` seconds, 30 by default, for the
second PC to be heard and then to connect):

```
& "$i\blueorbit.exe" pair --accept 123456 --node <node id> --json
```
```json
{"command":"pair","ok":true,"exit":0,"paired":true,"already":false,"peer":{"id":"<node id>","name":"<its Windows name>"},"connected":true,"message":"Paired with ...; it is connected."}
```

A wrong code: exit 1, `"error":"Wrong pairing code."`, `"tries_left":2`. After the third wrong code the code is used
up: ask the second PC for a new one (`pair --code` again). `--node` is the id (`this_pc.id` above) or the name the
main PC hears it by (`status`, `nearby[].name`: its Windows name); without it the only PC heard nearby is paired. Exit 2 with "No unpaired PC is heard nearby": the node does not run, the cable is out, or
Vela's firewall rule is missing on one PC (the button above). Pairing works only from the PC itself (the local API on 127.0.0.1), as in the dashboard.
More PCs: the main PC pairs up to 7 (the first is the second PC, each further one gets the slot `pc3` .. `pc8`;
the PC itself needs no other step). A ninth: exit 1 `refused`, `"error":"BlueOrbit Vela works with up to 8 PCs: this
PC and 7 more. Unpair one of them first to pair <new PC> instead."`.

## 7. Check again

`status --json` on the main PC: `"paired":[{"id":"<node id>","name":"<its name>","slot":"second","connected":true}]`; on the second PC:
`"paired":[{..., "connected":true}]`. `cable.links[].check` says `"ok"` once Vela's rule covers the cable and the PCs
are connected, even on Public; `"public-network"` with a `fix` sentence means something on that side blocks.

## 8. Start a model

`status` lists the models in Vela's own models folder (`models[].ready`). Starting one is the dashboard's Run screen
(`blueorbit open` opens it signed in), or the main PC's local API with the install's API key in
`<data>\keys\api.key` (readable by this Windows account only; send it as a header, never print it):

```
$k = (Get-Content "$env:LOCALAPPDATA\BlueOrbit\keys\api.key" -Raw).Trim()
Invoke-RestMethod http://127.0.0.1:50054/api/profiles -Headers @{ Authorization = "Bearer $k" } | ConvertTo-Json -Depth 4
Invoke-RestMethod http://127.0.0.1:50054/api/run -Method Post -ContentType application/json -Body '{"profile_id":"<id>"}' -Headers @{ Authorization = "Bearer $k" }
```

Then `status --json` shows it under `runs` (`"state":"starting"`, later `"ready"`). A model takes the PC's graphics
cards and memory while it runs: ask the person before starting one.

## Components: what a model needs on this PC

Run these on the PC they are about, from the install folder. They keep the rules above: the same exit codes as
`install` (`0` done, also "already there" and "nothing needed"; `1` a check failed: a file that does not match its
pinned SHA-256, a component a model here needs; `2` bad input or no source: an unknown model or component name, no
internet and no offline package, a folder that is no offline package; `3` needs the person: `--all-users` without
administrator rights, a model is running that uses the component; `4` the step failed: a download that failed three
times, a folder that could not be written), and `--json` prints one object with `command` (`"components"`), `ok` and
`exit`, plus `error_kind` and `error` (one sentence) when `ok` is false.

| Command | What it does |
|---|---|
| `blueorbit components [--json]` | The list: every component of the catalogue built into this `blueorbit.exe` that this PC's class can use, installed or not |
| `blueorbit components --plan [--model <id> \| --slot main\|second] [--hardware <report.json>] [--json]` | What this PC would fetch for that model (or slot), and its MB; changes nothing |
| `blueorbit components --get [--model <id> \| --slot <s> \| --names a,b] [--from <offline package folder>] [--into <folder> \| --all-users] [--json]` | Fetches and installs them: from their official sources, or with `--from` from the package only |
| `blueorbit components --remove <name> \| --remove-unused \| --remove-all [--json]` | Removes one, every one no model on this PC needs, or all |
| `blueorbit install --components <offline package folder> [--slot main\|second] [--into D \| --all-users] [--json]` | Installs from the package alone (no `--from`), as `components --get --from` |

The list (`components --json`; shortened):

```json
{"command":"components","ok":true,"exit":0,"catalogue":"<version>","root":"C:\\Users\\<you>\\AppData\\Local\\BlueOrbit",
 "managed":true,"line":"This PC runs models with llama.cpp on its AMD Radeon RX 7600 (Vulkan).",
 "items":[{"name":"llama-b13559-vulkan","version":"b13559","what":"llama.cpp b13559, Vulkan build","kind":"engine",
  "source":"github","licence":"MIT","installed":false,"bytes":0,"download_bytes":31118973,
  "needed_by":["<model id>"],"removable":false}],"model":null,"job":{"running":false,"done_bytes":0,"total_bytes":0,
  "component":null,"last":null}}
```

The plan for the model the person chose (`components --plan --model <id> --json`):

```json
{"command":"components","ok":true,"exit":0,"model":{"id":"<id>","missing":["llama-b13559-vulkan"],
 "download_bytes":31118973,"can_get":true,"line":"<model> needs 1 component(s) on this PC first (31 MB), from their official sources."},"items":[...]}
```

Tell the person what `--plan` says (the components, their sources and the MB) before `--get`: it downloads from the
internet. `--get` checks every file against its pinned SHA-256 before it is used (staged, then moved into place),
resumes a broken download and tries up to 3 times; its object has `outcome` (`installed`, `already-installed` or
`nothing-needed`), `installed` and `already` (names), `download_bytes`, `message` and `checks` (`[{ "mark", "line" }]`,
as `install`'s). `managed:false` (a PC with its own `vela-engines` and `vela-baselines` folders, found first)
means Vela fetches nothing there: `--get` answers `nothing-needed`. `--remove` refuses (exit 1) a component a model on
this PC needs; `--remove-all` is what the uninstaller runs.

## Calibration: read what Vela measured, and propose settings safely

Vela measures each PC itself (its memory speed; its models' speed where it tunes them) and writes it into one results
file that is safe to show (no names, folders, addresses, serial numbers or keys). An agent may read it and propose run
settings; only the person agrees to them, and Vela checks every value. The same exit codes and JSON as above
(`command` is `"calibrate"`).

| Command | What it does |
|---|---|
| `blueorbit calibrate [--read-only] [--json]` | The results (`vela-calibration/1`): each PC's hardware, memory layout and measured memory speed, what Windows can still commit there and the memory it keeps free (its own settings), what Vela learned on it (each drive's read speed, the context a card fits, a smaller form a model now starts in), the links, and each model's own speed on these PCs and cards with its method and number of requests (`vela-own-speeds/1`: answers of 64 tokens or more, kept across restarts; Vela's own tuning's figure where it tuned one), advice. Reads only |
| `blueorbit calibrate --measure [--no-save] [--json]` | This PC's memory test now (about 15 to 30 s) and saved into the results file. Refused while a model runs on this PC (exit 3) |
| `blueorbit calibrate --propose <proposal.json> [--json]` | Checks a proposal with the Vela that runs here, one verdict per key. Saves nothing (exit 1 when a key is refused) |
| `blueorbit calibrate --propose <proposal.json> --apply --yes [--json]` | The same check, then, only if every key passed, saves it into the preset's settings. `--yes` is the person's agreement; without it, exit 3 |

A proposal is one preset and only tuning keys:

```json
{ "schema": "vela-proposal/1", "profile_id": "qwen3.8-flash-next-ud-iq2_xs/main-exact",
  "set": { "draft_threshold": 0.35 },
  "why": "On this PC's measured runs, a lower draft threshold kept more drafted tokens; drafting never changes a greedy answer." }
```

| Key | Class | Proposals |
|---|---|---|
| `split_k` | 2 at the exact tier; 3 on a Fast tier | Only for a split preset (none ships in the public version): allowed on the exact tier, when each PC keeps its own "Leave free memory" amount of RAM free after the load (8 GB by default, never under 6 GB) and Windows can still hand out 2 GB more there (memory plus the paging file); refused on a Fast tier and for Qwen (its split is in its pool config) |
| `vram_reserve_mib` | 2; 3 on a Fast tier | Allowed on the exact tier; a smaller reserve is refused when the last measured start would keep less VRAM free than the PC's "Leave free on the display card" amount (1 GB by default) on the card that drives its screen, or, on another card, than the reserve the model keeps there (300 MiB plus the PC's "Leave extra free on the other graphics cards") |
| `prompt_chunk` | 1-2 | The engines whose settings carry it: DeepSeek, GLM, NemoChonk's maya-nemochonk and llama.cpp; refused for Strata's models (Strata chooses its own) |
| `draft_threshold`, `draft_suffix`, `draft_cum`, `draft` | 1 | Allowed: drafting never changes a greedy answer |
| anything else | a choice | Refused: "a choice for the person in Settings, not a tuning setting" |

The check's answer has `verdicts` (`key`, `class`, `verdict`: `ok` or `refused`, `line`: one sentence), `identity`
(`kept`, or "custom: answers may differ slightly from the default settings" for a class-2 change), `applies`
(`next_start`) and the settings' `revision`. After `--apply --yes` the run is `custom`, with its reasons, as any setting
makes it; Settings' reset returns it to the preset. A change applies at the model's next start: Vela never restarts a
model, and neither may you.

Rules for an agent:

- Never edit files in Vela's data folder (settings, `calibrated\`, the results file) or the presets. Vela checks every
  value it reads back: an edited tuning record is set aside, and it can cost the person their tuning.
- Never measure while the person uses a model; the command refuses anyway.
- Never grant "Lock pages in memory", even with administrator rights (no Local Security Policy, `ntrights`, scripts or
  API calls): tell the person the Settings row exists; the choice and Windows' prompt are theirs.
- A figure labelled "estimate" is not a measurement: do not present it as one. A VOID figure ran but does not count
  (its `void_reason` says why).
- Show the person the check's sentences, and run `--apply --yes` only after a clear yes.
- The results file is safe to show, but sending it anywhere is the person's choice.

## The command install (INSTALL-COMMAND.txt)

BlueOrbit may give the person `INSTALL-COMMAND.txt` (made from a signed release) instead of a release folder. Its command is the second front door, with the same rules as Setup: it
downloads `BlueOrbitVela-Setup-<version>.exe` into `%TEMP%` (`Invoke-WebRequest -UseBasicParsing -OutFile`), compares
`Get-FileHash -Algorithm SHA256` with the SHA-256 written in the command, deletes the file and stops when they differ,
and otherwise runs it with `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CURRENTUSER /BOCOMPONENTS=auto` (per user, the
main PC; no administrator prompt), waits for it and deletes it. Its second, longer command first downloads
`release-manifest.json` and its `.sig` and checks them with Windows' `ssh-keygen -Y verify` (namespace
`blueorbit-update`, BlueOrbit's release key written in the command, its fingerprint printed) before it trusts the SHA-256:
prefer that one.

- Running it accepts the Terms of Use, like `--yes`: show the person `TERMS.txt` (the file gives its address) and run
  it only after they say they accept.
- Paste the command as it is. Never change it into a pipe (`| iex`) and never run anything from a download that has
  not passed the SHA-256 check.
- The result is Setup's exit code (`0` installed). Then check with `& "$env:LOCALAPPDATA\Programs\BlueOrbit\blueorbit.exe"
  status --json` as in step 5. For the second PC, or with a release folder, use `install` (steps 2 and 3): it checks
  the signature and every file.
- Offline: Setup run beside a `BlueOrbitVela-components-<version>` folder installs the components from it; on a PC
  with Vela, `blueorbit install --components <folder>`.

## Updating later

On each PC, with no model running there (ask the person first), from the install folder:

```
& "$env:LOCALAPPDATA\Programs\BlueOrbit\blueorbit.exe" update --github --json; $LASTEXITCODE
```

It takes BlueOrbit's newest GitHub release exactly as Vela's "Update now" does: BlueOrbit's signature on the
release's manifest (the key built into Vela), a version newer than the installed one (never an older one), the Setup
downloaded into `<data>\updates\github\<version>\` and checked against its signed size and SHA-256. Then it starts that
Setup silently for this install (its folder and role; Setup keeps its tasks) and ends at once; Setup waits for it,
stops Vela if it runs, replaces the files and does not start Vela again. Expected (shortened):

```json
{"command":"update","ok":true,"exit":0,"source":"github","outcome":"setup-started","version":"<new version>",
 "install_dir":"C:\\Users\\<you>\\AppData\\Local\\Programs\\BlueOrbit",
 "setup":"C:\\Users\\<you>\\AppData\\Local\\BlueOrbit\\updates\\github\\<new version>\\BlueOrbitVela-Setup-<new version>.exe",
 "setup_log":"C:\\Users\\<you>\\AppData\\Local\\BlueOrbit\\updates\\BlueOrbitVela-update-<new version>.log",
 "message":"Setup for BlueOrbit Vela <new version> runs now, silently: ...","checks":[{"mark":"pass","line":"signature: ..."}]}
```

Wait about a minute, then `status --json` until `installed.version` is the new one, and start Vela again (step 4).
Other outcomes: `"up-to-date"` (GitHub's newest is this version, or older: nothing to do, exit 0); `--check` gives
`"available"` with `setup_bytes` and downloads no Setup; `"run-elevated"` for an all-users install from a normal
window (the checked Setup's path is in `setup`: the person runs it, Windows asks them; from their "Run as
administrator" window `update --github` runs it silently itself). Refusals: exit 1 the release did not pass a check;
2 GitHub does not answer (one line in `error`), nothing is published, or this copy was not installed by Setup; 3 a
model runs on this PC. Without `--github`, `update` takes GitHub too unless the person set an update source in
Settings (then it uses that folder or address, as before).

## Removing it again

Ask the person first, and stop any model on that PC. Then:

```
& "$env:LOCALAPPDATA\Programs\BlueOrbit\blueorbit.exe" uninstall --yes --json; $LASTEXITCODE
```

It finds this install's own uninstaller (`unins000.exe` in the install folder; `--dir` names another install) and
runs it with `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG=...`: it stops Vela and removes the program, its tasks and
every component Vela installed (it runs `blueorbit components --remove-all`). The data folder (the pairing and keys) is
always kept: `"data_folder":"kept"` and its path in `data_dir`. Deleting it is the person's choice: `--remove-data`
leaves out `/SUPPRESSMSGBOXES`, so the uninstaller asks the person its own question in a window ("Also delete the
BlueOrbit Vela data folder?", default No; `"data_folder":"asked"`); never answer it for them. Run from the install
folder's own `blueorbit.exe`, as above, it starts the uninstaller and ends at once (`"outcome":"uninstall-started"`;
the uninstaller cannot remove a program that waits for it): check after about a minute that
`<install folder>\blueorbit.exe` is gone. Run from a `blueorbit.exe` elsewhere it waits, and `"outcome":"uninstalled"`
means the program is gone. Refusals: exit 3 while a model runs on the PC, or for an all-users install from a window
that is not elevated (the person runs it in their "Run as administrator" window); exit 2 when no install Setup made is
there; exit 4 when the uninstaller failed (`uninstaller_log` says why). Without `--yes` it asks on a console and
refuses with `--json`. The uninstaller itself also still works:
`"<install folder>\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES`.

## Rehearsing without installing

`install --test --dir <scratch folder> --data-dir <scratch folder>` runs Setup's test install (`/BOTEST=1`): no entry
in Settings > Apps, the Start-menu entries inside `<dir>\test-startmenu`, no task registered, no tasks ticked. Remove
it with `<dir>\unins000.exe /VERYSILENT /SUPPRESSMSGBOXES`.
