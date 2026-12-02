<div align="center">

# Qbuntu

**A free, open-source, distraction-free study operating system for Queensland students.**

Built on Lubuntu · Runs on old and low-end hardware · Works offline

[![Latest release](https://img.shields.io/github/v/release/Sammakesstuff/qbuntu?label=latest%20release)](https://github.com/Sammakesstuff/qbuntu/releases/latest)
[![License: Unlicense](https://img.shields.io/badge/license-Unlicense-blue.svg)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/Sammakesstuff/qbuntu/total)](https://github.com/Sammakesstuff/qbuntu/releases)

[**Download**](https://github.com/Sammakesstuff/qbuntu/releases/latest) · [Install guide](#-installing-the-virtualbox-image) · [Features](#-features) · [FAQ](#-faq) · [Contributing](#-contributing)

</div>

---

## 📖 What is Qbuntu?

Qbuntu is a Linux distribution made for studying. It takes [Lubuntu](https://lubuntu.me/), a lightweight official flavour of Ubuntu, and turns it into a focused learning environment: the tools students actually need, a built-in way to block distractions, and a library of educational content that works **without an internet connection**.

It's built for Queensland students, but nothing about it is locked to Queensland. Anyone who wants a quiet, fast, free computer to study on can use it.

### Why we made it

- **Distractions are the biggest problem.** A normal laptop has games, social media and endless tabs one click away. Qbuntu has a study timer and site blocker built in, so focus is the default, not something you have to fight for.
- **Not every student has a fast computer or reliable internet.** Qbuntu is designed to run on old and low-spec machines, down to around **1 GB of RAM**, and keeps a reference library on the device so study doesn't stop when the Wi-Fi does.
- **Software shouldn't cost money to learn with.** Everything in Qbuntu is free and open source, and the project itself is released into the public domain.

---

## ✨ Features

### 🎯 Focus: study timer and site blocker
Qbuntu ships with **Focus**, a study tool that combines a session timer with a website blocker. Start a study session and distracting sites are blocked until the timer ends. When the session is over, everything goes back to normal.

### 📚 Offline library with Kiwix
[Kiwix](https://kiwix.org/) lets you read whole websites offline, such as encyclopedias, textbooks and reference material, stored as compact `.zim` files. Qbuntu includes Kiwix and offline educational content, so students can research and revise with no internet at all. More content packs can be downloaded from the [Kiwix library](https://library.kiwix.org/) and added any time.

### 🧑‍🎓 Education apps, ready to go
Qbuntu comes with a set of free education and productivity apps already installed and set up, so there's nothing to hunt down or configure before you start studying.

### 🪶 Lightweight by design
Built on Lubuntu and the LXQt desktop, Qbuntu boots quickly and stays responsive on hardware that struggles with Windows or a full Ubuntu desktop. It's a practical way to give an old laptop a second life as a dedicated study machine.

### 🔓 Free and open
No licence fees, no accounts, no ads, no tracking. Qbuntu is released under [The Unlicense](LICENSE), so you're free to use, copy, modify and share it however you like.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **CPU** | 64-bit (x86_64) processor | Dual-core or better |
| **RAM** | ~1 GB | 2 GB or more |
| **Storage** | 25 GB free | 30 GB+ free |
| **Internet** | Not required for everyday use | Useful for updates and extra Kiwix content |

**Running it in a virtual machine?** You'll also need:
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 7.x on Windows, macOS or Linux
- A host computer with enough RAM to give the VM 2 GB while still running itself (4 GB+ total is comfortable)
- Hardware virtualisation (Intel VT-x / AMD-V) turned on in your BIOS/UEFI. It's on by default on most modern computers.

---

## 📦 Installing the VirtualBox image

The quickest way to try Qbuntu is the pre-built VirtualBox image on the [Releases page](https://github.com/Sammakesstuff/qbuntu/releases/latest). GitHub limits each release file to 2 GB, so the roughly 10 GB image is split into six parts that you join back together after downloading.

### 1. Download
From the [latest release](https://github.com/Sammakesstuff/qbuntu/releases/latest), download **all** of these into the same folder:

- `Qbuntu.ova.001` to `Qbuntu.ova.006`
- `SHA256SUMS.txt`

### 2. Join the parts into `Qbuntu.ova`

**Windows** (open Command Prompt in the download folder):
```cmd
copy /b Qbuntu.ova.001 + Qbuntu.ova.002 + Qbuntu.ova.003 + Qbuntu.ova.004 + Qbuntu.ova.005 + Qbuntu.ova.006 Qbuntu.ova
```
> 💡 Got [7-Zip](https://www.7-zip.org/)? Right-click `Qbuntu.ova.001` → **7-Zip → Combine files** instead.

**macOS / Linux** (in a terminal, in the download folder):
```bash
cat Qbuntu.ova.0* > Qbuntu.ova
```

### 3. Check the download (optional but recommended)
Make sure nothing got corrupted on the way:

**Windows (PowerShell):**
```powershell
Get-FileHash Qbuntu.ova -Algorithm SHA256
```
**macOS / Linux:**
```bash
sha256sum Qbuntu.ova        # macOS: shasum -a 256 Qbuntu.ova
```
The result should match the `Qbuntu.ova` line in `SHA256SUMS.txt`. If it doesn't, re-download whichever part's hash doesn't match the other lines in that file.

### 4. Import into VirtualBox
1. Open VirtualBox and choose **File → Import Appliance**.
2. Select `Qbuntu.ova` and click **Next**.
3. Check the settings. Set **RAM** to no more than half of your computer's memory (**2048 MB** works well).
4. Click **Finish** and wait for the import to complete. VirtualBox checks the image's built-in manifest as it goes.
5. Select **Qbuntu** in the VirtualBox list and click **Start**.

Once it's imported you can delete the `.ova` and the parts to free up space.

---

## 🚀 Getting started

1. **Boot Qbuntu** and log in.
2. **Start a Focus session** before you study. Pick a duration and distracting sites stay blocked until the timer finishes.
3. **Open Kiwix** to browse the offline library, with no internet needed.
4. **Connect to the internet when you can** to get updates:
   ```bash
   sudo apt update && sudo apt upgrade
   ```

---

## ❓ FAQ

<details>
<summary><b>Is Qbuntu an official Ubuntu or Lubuntu release?</b></summary>

No. Qbuntu is an independent community project built on top of Lubuntu. It isn't affiliated with or endorsed by Canonical, the Lubuntu team, or the Queensland Department of Education.
</details>

<details>
<summary><b>Can I install it on a real computer instead of a VM?</b></summary>

The current release is a VirtualBox image. A bootable installer ISO for real hardware is planned. Until then, the VM is the supported way to run Qbuntu.
</details>

<details>
<summary><b>Why is the download split into six files?</b></summary>

GitHub doesn't allow any single release file larger than 2 GB. The image is about 10 GB, so it's split into parts that you join back together with one command (see [step 2](#2-join-the-parts-into-qbuntuova)).
</details>

<details>
<summary><b>The VM is slow. What can I do?</b></summary>

- Give it 2 GB of RAM and 2 CPU cores in **Settings → System**.
- Make sure hardware virtualisation (VT-x / AMD-V) is enabled in your BIOS.
- Close heavy apps on your host computer while the VM runs.
</details>

<details>
<summary><b>VirtualBox says "VT-x is not available" or the VM won't start.</b></summary>

Hardware virtualisation is turned off in your BIOS/UEFI, or another hypervisor is using it. Enable **Intel VT-x / AMD-V (SVM)** in your BIOS. On Windows, Hyper-V, WSL2 or Memory Integrity can also get in the way.
</details>

<details>
<summary><b>The hash doesn't match.</b></summary>

One of the parts didn't download completely. Compare each part's hash against `SHA256SUMS.txt`, re-download the one that doesn't match, and join them again.
</details>

<details>
<summary><b>Can I add more offline content?</b></summary>

Yes. Download any `.zim` file from the [Kiwix library](https://library.kiwix.org/), such as Wikipedia, Khan Academy, textbooks or Stack Exchange sites, and open it in Kiwix.
</details>

---

## 🗺️ Roadmap

- [x] v1.0.0: pre-built VirtualBox image
- [ ] Bootable installer ISO for real hardware
- [ ] Smaller, trimmed download
- [ ] More pre-loaded offline content packs
- [ ] Classroom / teacher configuration options

Got an idea? [Open an issue](https://github.com/Sammakesstuff/qbuntu/issues/new).

---

## 🤝 Contributing

Contributions are welcome, whether it's code, testing, documentation or ideas.

- **Found a bug?** [Open an issue](https://github.com/Sammakesstuff/qbuntu/issues) and include what you were doing, what you expected, and what happened (screenshots help).
- **Want a feature?** Open an issue describing it and why it would help students.
- **Want to contribute code?** Fork the repo, make your changes on a branch, and open a pull request.

Testing Qbuntu on real-world student hardware, especially older laptops, is especially valuable. Let us know how it runs.

---

## 👥 Credits

Qbuntu is created by **Sam Phelan** ([@Sammakesstuff](https://github.com/Sammakesstuff)) and **Harrison Overs**.

Built on the work of:
- [Lubuntu](https://lubuntu.me/) and [Ubuntu](https://ubuntu.com/)
- [Kiwix](https://kiwix.org/) and the [openZIM](https://openzim.org/) project
- The wider free and open-source software community

---

## 📄 License

Qbuntu's own files are released into the public domain under [The Unlicense](LICENSE). Use them however you like.

Qbuntu includes third-party software and content (such as Lubuntu, Kiwix and the offline content packs), each of which remains under its own licence.
