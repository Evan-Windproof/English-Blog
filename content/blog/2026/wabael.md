---
title: 'WabAEL: A Text-Only Web Browser for Linux'
description: 'Introducing WabAEL 1.0.1 and how to install and use it.'
date: 2026-12-14
updated: 2026-12-14
tags: [Open source, technology, Linux, Browser]
category: Project
slug: wabael
draft: false
language: en
---

## What's WabAEL?

Name: WabAEL

Type: Text-only terminal web browser

Primary platform: Linux

Language: C (C17)

License: GPL-3.0

Was AI used in development? Yes. Codex assisted with most of the earlier development. For Phase 8, I worked through version management, documentation and release preparation myself on Arch Linux, with AI guidance.

Current version: 1.0.1

The name is made up of Wab, from Web, and AEL, the first three letters of my other browser project, [Aelthoren](https://github.com/Evan-Windproof/Aelthoren). They are independent projects, though. WabAEL does not use Gecko or Chromium.

**WabAEL — The Web, in its purest form.**

## Why?

I mainly use Arch Linux these days, and I increasingly enjoy doing things directly in the terminal. If all I want to do is read some technical documentation, look at the text on a webpage, or download a file, do I really need to open a graphical browser every time?

That is how WabAEL came about. Of course, text browsers are nothing new. Lynx and w3m have existed for a long time. This is more of a personal experiment than an attempt to replace them.

## Installation

The [GitHub Release](https://github.com/Evan-Windproof/WabAEL/releases/tag/v1.0.1) now provides precompiled binaries for five Linux distributions, so not everyone needs to build from source.

### Direct download (recommended)

| Distribution | Download |
| --- | --- |
| Arch Linux | [x86_64](https://github.com/Evan-Windproof/WabAEL/releases/download/v1.0.1/wabael-1.0.1-arch-linux-x86_64.tar.gz) |
| Debian 13 | [x86_64](https://github.com/Evan-Windproof/WabAEL/releases/download/v1.0.1/wabael-1.0.1-debian-13-x86_64.tar.gz) |
| Ubuntu 24.04 LTS | [x86_64](https://github.com/Evan-Windproof/WabAEL/releases/download/v1.0.1/wabael-1.0.1-ubuntu-24.04-lts-x86_64.tar.gz) |
| Fedora 43 | [x86_64](https://github.com/Evan-Windproof/WabAEL/releases/download/v1.0.1/wabael-1.0.1-fedora-43-x86_64.tar.gz) |
| openSUSE Tumbleweed | [x86_64](https://github.com/Evan-Windproof/WabAEL/releases/download/v1.0.1/wabael-1.0.1-opensuse-tumbleweed-x86_64.tar.gz) |

[Source archive](https://github.com/Evan-Windproof/WabAEL/releases/download/v1.0.1/wabael-1.0.1-source.tar.gz) · [SHA256SUMS](https://github.com/Evan-Windproof/WabAEL/releases/download/v1.0.1/SHA256SUMS)

Download the archive matching your distribution and CPU architecture, extract it, and run the browser. For example, on Arch Linux, run the following in your download directory:

```bash
tar -xzf wabael-1.0.1-arch-linux-x86_64.tar.gz
cd wabael-1.0.1-arch-linux-x86_64
./wabael
```

No root privileges or compilation are required. If you want to run `wabael` from any directory, you can install it locally from the extracted directory:

```bash
install -Dm755 wabael "$HOME/.local/bin/wabael"
install -Dm644 wabael.1 "$HOME/.local/share/man/man1/wabael.1"
```

Make sure `~/.local/bin` is in your PATH. You can also read the manual directly using `man -l wabael.1`.

These are dynamically linked x86_64 binaries, not universal Linux executables. Compatible libcurl, libxml2, ncursesw, terminfo and CA certificates are still required. If shared-library versions do not match, build from source instead. Minimal Fedora and openSUSE installations also need the relevant character conversion modules listed below.

If you downloaded SHA256SUMS, run the following in the directory containing the archive:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

Check that your downloaded archive is reported as OK.

### Build from source

For other distributions or CPU architectures, or if the binary does not work, you can try building from source. Other CPU architectures have not been verified.

#### Dependencies

Arch Linux:

```bash
sudo pacman -S --needed base-devel git pkgconf curl libxml2 ncurses ca-certificates
```

Debian / Ubuntu:

```bash
sudo apt install build-essential git pkg-config libcurl4-openssl-dev libxml2-dev libncurses-dev ca-certificates
```

Fedora:

```bash
sudo dnf install gcc make git pkgconf-pkg-config libcurl-devel libxml2-devel ncurses-devel glibc-gconv-extra ca-certificates
```

openSUSE Tumbleweed:

```bash
sudo zypper install gcc make git pkg-config libcurl-devel libxml2-devel ncurses-devel glibc-gconv-modules-extra ca-certificates
```

Running `make test` also requires Python 3 and the OpenSSL command-line tool.

#### Build and install

```bash
git clone --branch v1.0.1 https://github.com/Evan-Windproof/WabAEL.git
cd WabAEL
make && sudo make install
```

If you do not want to install it, simply run `./build/wabael` after building.

For a user-local installation:

```bash
make PREFIX="$HOME/.local" install
```

Make sure `~/.local/bin` is in your PATH.

AUR publication is on hold because new AUR account registration is temporarily closed.

## About 1.0.1

This version mainly addresses compatibility across Linux distributions. It fixes fragment navigation with older libcurl versions and restores Shift_JIS decoding in minimal Fedora and openSUSE environments by installing the missing character conversion modules.

Arch Linux, Debian 13, Ubuntu 24.04 LTS, Fedora 43 and openSUSE Tumbleweed have all passed build, automated regression, and installation and uninstallation tests in containers. I also tested earlier builds on my Arch Linux computer; this does not mean the other distributions have been tested on physical machines.

GitHub Actions now builds, tests and packages the distribution-specific archives and SHA-256 checksums when I push a new version tag, then creates a draft release. I no longer need to package every version manually.

## Usage

After installation, open a terminal and run:

```bash
wabael
```

You can also open a URL or search directly from the shell:

```bash
wabael https://example.com
wabael --search "Arch Linux"
```

The default search provider is DuckDuckGo Lite, not a search engine developed by WabAEL.

### Browsing

Press Ctrl+L to open the address editor, Ctrl+U to clear the field, then type a URL or search query and press Enter. Links are numbered. You can select them with Tab, or type the link number and press Enter.

Some useful shortcuts:

| Keys | Action |
| --- | --- |
| Ctrl+L | Address bar |
| Tab / Shift+Tab | Select links or form controls |
| Enter | Open a link or activate a control |
| j / k | Scroll down / up |
| [ / ] | Back / forward |
| r | Reload |
| t / x | Open / close a tab |
| } / { | Next / previous tab |
| / | Find in page |
| n / N | Next / previous match |
| Ctrl+D | Add a bookmark |
| B | Bookmarks |
| Y | History |
| S | Settings |
| W | Download selected link |
| M | Download manager |
| i | Page information |
| q | Quit |

Note that shortcuts are case-sensitive.

### Forms and downloads

WabAEL does more than display text. It also supports native HTML forms. Use Tab to focus a field and Enter to edit it, Space to toggle checkboxes or select radio buttons, and then select the submit button and confirm the submission.

I used the [httpbin form test page](https://httpbin.org/forms/post) to test text entry and form rendering. I also successfully downloaded a Linux kernel source archive of around 155 MiB. Press M to see download progress and the saved file path.

JavaScript-dependent buttons and some HTML control types are not supported. Form layout still has a few rough edges.

### Other ways to use it

To print a webpage as plain text instead of opening the interactive interface:

```bash
wabael --dump https://example.com
wabael --dump https://example.com | less
```

For private mode with cookies disabled:

```bash
wabael --private --no-cookies
```

Private mode reduces local persistence; it does not make you anonymous online. Downloaded files remain on disk.

For further details, see the command-line help and the Linux manual:

```bash
wabael --help
man wabael
```

To uninstall, run `sudo make uninstall` in the source directory. For a user-local installation, use `make PREFIX="$HOME/.local" uninstall`. Personal configuration and browsing data are retained. If you installed the precompiled binary with the install commands above, uninstall it with `rm -f "$HOME/.local/bin/wabael" "$HOME/.local/share/man/man1/wabael.1"`.

## Performance

Some Phase 7 measurements from a Debian 13.7 x86-64 test environment:

| Metric | Result |
| --- | --- |
| Executable size | 203496 bytes (about 199 KiB) |
| Home RSS | 7288 KiB |
| One-page RSS | 8028 KiB |
| 16-tab RSS | 8192 KiB |
| Startup to home (median) | 13.603 ms |

These are not fixed memory requirements for every webpage, and the executable size excludes its shared-library dependencies. These figures are from 0.7.0-dev, not new measurements of 1.0.1. See the [full benchmark report](https://github.com/Evan-Windproof/WabAEL/blob/v1.0.0/docs/BENCHMARKS.md).

## Miscellaneous

WabAEL does not support JavaScript or full CSS rendering, so it cannot be expected to work with every modern website. Independent third-party security auditing and coverage-guided fuzz testing have not been completed. I would not recommend using it for sensitive account activity at this point.

For me, WabAEL is primarily a personal interest project. Even if I end up being its only user, I think that is enough. After 1.0.0, the project will move into infrequent maintenance rather than continuing to add features through new development phases.

## Links

GitHub: <https://github.com/Evan-Windproof/WabAEL>

Downloads: <https://github.com/Evan-Windproof/WabAEL/releases/tag/v1.0.1>
