<!--
  utmpage-readme.md — README for utm-import.pages.dev
  GitHub: 0x74shelby
-->

<h1 align="center">🖥️ UTM Import Wizard</h1>

<p align="center">
  <em>Import OVA and VMDK virtual machines into UTM on macOS — no CLI required.</em><br/>
  <sub>Built by <a href="https://github.com/0x74shelby">@0x74shelby</a> · Runs at <a href="https://utm-import.pages.dev">utm-import.pages.dev</a></sub>
</p>

<p align="center">
  <img alt="Static Site" src="https://img.shields.io/badge/Build-Static%20%2F%20No%20Deps-0a0a0a?style=flat-square"/>
  <img alt="Platform" src="https://img.shields.io/badge/Platform-macOS%20%2F%20Apple%20Silicon-silver?style=flat-square&logo=apple&logoColor=white"/>
  <img alt="UTM" src="https://img.shields.io/badge/Requires-UTM%20(Free)-3366ff?style=flat-square"/>
  <img alt="Formats" src="https://img.shields.io/badge/Formats-.ova%20%7C%20.vmdk%20%7C%20qcow2-ff9933?style=flat-square"/>
  <img alt="Hosted" src="https://img.shields.io/badge/Hosted-Cloudflare%20Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white"/>
</p>

---

## 🤔 What Is This?

**UTM Import Wizard** is a guided, step-by-step web tool that walks you through importing virtual machines into [UTM](https://mac.getutm.app) on macOS — without touching a terminal once.

If you've ever downloaded a `.ova` or `.vmdk` file from VulnHub, HackTheBox, or any other platform and then stared at UTM wondering "...now what?" — this is for you.

I built it because every time I pointed someone to a CTF writeup, the first question was always "how do I actually run the box?" The answer is always the same four steps. So I turned those four steps into a proper wizard instead of re-explaining it in every writeup comment.

---

## 🎯 Who This Is For

- 🔐 **Security students and CTF players** running VulnHub or HackTheBox machines locally on a Mac
- 🍎 **Apple Silicon users** (M1/M2/M3/M4) who can't use VirtualBox or older VMware builds
- 💻 **Anyone switching from VMware or VirtualBox** to UTM and bringing their existing `.vmdk` files with them
- 🔰 **Beginners** who want to practice pentesting without needing to memorise `qemu-img` commands

---

## ✨ What It Does — The 4-Step Flow

The wizard walks you through four stages in plain English:

### Step 1 — Install UTM 🛠️
Checks whether UTM is already on your machine. If not, it walks you through downloading the `.dmg` from [mac.getutm.app](https://mac.getutm.app) and dragging it into Applications. Free, takes two minutes.

### Step 2 — Choose Your Method 📂
Asks what kind of file you have and points you at the right path:

| What you have | What to choose |
|---|---|
| `.ova` file (downloaded from VulnHub, etc.) | **Convert OVA → qcow2** (most common) |
| `.vmdk` file from VMware or VirtualBox | **Convert VMDK → qcow2** |
| `.vmdk` file you want to try importing as-is | **Direct VMDK Import** (faster, but may not always work) |

### Step 3 — Convert Your File ⚙️
Guides you through running the conversion using `qemu-img` — the tool ships with UTM so you don't need to install anything extra. The wizard tells you the exact command to run, what the output should look like, and what to do if it errors.

### Step 4 — Import into UTM 📥
Takes you through creating a new VM in UTM, attaching your converted disk image, setting the right architecture and memory, and booting it up. Covers the common gotchas: network mode (host-only vs NAT), display settings, and why the VM might not boot on first try.

---

## 🗂️ Supported File Formats

| Format | Description | Supported |
|---|---|---|
| `.ova` | Open Virtualization Archive — packaged VM from VMware, VirtualBox, or VulnHub | ✅ Yes |
| `.vmdk` | VMware Virtual Machine Disk — raw disk image | ✅ Yes |
| `.qcow2` | QEMU disk format — UTM's native format | ✅ Yes (direct import) |
| `.vhd` / `.vhdx` | Hyper-V disk format | ⚠️ Manual conversion needed |
| `.iso` | Bootable installation media | ⚠️ Different flow — use UTM's built-in ISO option |

---

## 🚀 Using the Wizard

No installation. No account. Just open it:

**👉 [utm-import.pages.dev](https://utm-import.pages.dev)**

Walk through the steps in order. The wizard saves your progress between steps so you don't lose your place if you need to go install UTM first and come back.

---

## 🏗️ Project Structure

This is a static HTML site — no framework, no build step, no backend.

```
utm-import.pages.dev/
├── index.html               # Step 1 — UTM install check
├── choose-conversion.html   # Step 2 — Pick your conversion method
├── convert-ova.html         # Step 3a — OVA → qcow2 path
├── convert-vmdk.html        # Step 3b — VMDK → qcow2 path
├── import-vm.html           # Step 4 — Import into UTM
└── assets/                  # Images, icons, styles
```

Every page is a self-contained HTML file. You can open any of them directly in a browser — no server required.

---

## 💻 Running Locally

Clone the repo and serve it with anything:

```bash
# Python (no install needed — ships with macOS)
python3 -m http.server 8080

# Node
npx serve .

# Or just open index.html directly in your browser
open index.html
```

Then visit `http://localhost:8080`.

---

## ❓ Frequently Asked Questions

### Does this work on Apple Silicon (M1/M2/M3/M4)?
Yes — that's actually the main reason it exists. UTM is QEMU-based and runs natively on Apple Silicon. It's the best free option for running x86 VMs on an M-series Mac, which is why I wrote this guide specifically for that setup.

### Do I need to install anything besides UTM?
No. `qemu-img` — the conversion tool used in Step 3 — ships bundled inside UTM itself. Once UTM is installed you have everything you need.

### Will this work with VulnHub machines?
Yes. VulnHub machines are almost always distributed as `.ova` files. That's the most common path in the wizard (Step 2, Option 1).

### My VM boots but I can't reach it from my host machine — what's wrong?
Almost certainly a network mode issue. In UTM, go to VM Settings → Network and check the mode. For CTF labs you usually want **Host Only** (so the VM is reachable from your Mac but not exposed to your LAN). The wizard covers this in Step 4.

### Can I use this with HackTheBox or TryHackMe VMs?
Both platforms primarily use their own VPN + cloud infrastructure, so you connect to their machines over OpenVPN rather than running them locally. That said, if you're downloading an `.ova` from either platform to run offline, the wizard handles it the same way.

### The qemu-img conversion failed — what do I do?
Check the error message first. The most common causes are: a corrupt `.ova` download (re-download and verify the SHA256 if the platform provides one), not enough free disk space (qcow2 files can be large during conversion), or a path with spaces in it (wrap your file paths in quotes). The wizard covers each of these.

### Is this tool affiliated with UTM or the UTM project?
No — this is an independent community guide. UTM is open-source software maintained separately at [mac.getutm.app](https://mac.getutm.app). I just built a friendly wrapper around the workflow I use myself.

---

## 🔧 Tech Stack

| Layer | What's used |
|---|---|
| Markup | Plain HTML5 |
| Styling | Tailwind CSS (CDN) |
| Fonts | Google Fonts — Space Grotesk + Inter |
| Hosting | Cloudflare Pages |
| Build | None — zero dependencies |

---

## 🤝 Contributing

Found a step that's confusing? A file format that isn't covered? A gotcha that bit you that isn't mentioned?

Open an issue or a pull request — genuinely appreciate it. This is a guide I maintain based on what actually trips people up, so real-world feedback is the most useful thing.

1. Fork the repo
2. Make your changes directly in the HTML (no build step)
3. Open a pull request with a quick note on what you changed and why

---

## 📜 License

MIT — do whatever you want with it, attribution appreciated but not required.

---

## 👤 Author

Built and maintained by **0x74shelby** — security engineer, CTF player, occasional malware historian.

- 🌐 **Portfolio** — [0x74shelby.pages.dev](https://0x74shelby.pages.dev)
- 💻 **GitHub** — [@0x74shelby](https://github.com/0x74shelby)
- 💼 **LinkedIn** — [in/0x74shelby](https://www.linkedin.com/in/0x74shelby)
- 🐦 **Twitter / X** — [@0x74shelby](https://x.com/0x74shelby)

I built this because I kept answering the same "how do I run this box on my Mac?" question. If it saves you an hour of googling, it's done its job.

---

<p align="center">
  <sub>© 2026 0x74shelby — UTM Import Wizard · <a href="https://utm-import.pages.dev">utm-import.pages.dev</a></sub>
</p>
