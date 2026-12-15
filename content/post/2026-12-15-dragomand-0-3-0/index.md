---
title: "Dragomand 0.3.0: offline translation for the Linux desktop"
author: "Blagovest Petrov"
date: 2026-12-15T17:37:00+02:00
description: "Dragomand is a small Linux daemon that gives desktop applications offline machine translation over D-Bus, using Mozilla's Firefox Translations models. Version 0.3.0 brings 57 languages, weekly model updates and openSUSE Tumbleweed packages for 64-bit ARM."
tags:
  - "Linux"
  - "Open Source"
  - "Translation"
  - "D-Bus"
  - "KDE"
  - "Rust"
categories:
  - "Programming"
---

Firefox has had offline translation for a while now. It runs Mozilla's small Bergamot/Marian models right on your machine and nothing is sent to Google or anyone else. I always wanted the same thing for the rest of the desktop: to translate something in Kate, in LibreOffice or just from KRunner, without copy-pasting it into a browser. So I wrote Dragomand.

# [>>dragomand.l10n-bg.dev<<](https://dragomand.l10n-bg.dev/)

Dragomand is a small per-user daemon. It runs the same models as Firefox and offers translation to every application over D-Bus (`dev.l10n_bg.dragomand.Translator1`). The daemon downloads the models when they are needed, checks them with SHA-256 and keeps only one copy of each in memory, no matter how many programs are using it. The text stays on your machine, the network is used only for downloading models. There is no service to enable, D-Bus starts it when something asks for a translation and it exits when idle.

The fastest way to try it is from the terminal:

```
$ dragomanctl translate -f bg -t en "Добро утро. Как си днес?"
Good morning. How are you today?
```

The first call downloads the model for the pair, around 40 MB. A loaded pair takes about 260 MiB of RAM. There is a memory budget (512 MiB by default) and the least used pairs are unloaded when it is full. Besides the command line client, there are integrations for KRunner and GNOME Shell search, a LibreOffice extension, a Kate plugin, and for KDE a small app called Krakoman, a System Settings module and a Plasma widget.

![Krakoman translating Bulgarian into English](img/krakoman-translate.png)

![The Translate selection dialog in LibreOffice Writer](img/libreoffice-translate.png)

![Translate Selection in Kate's Tools menu](img/kate-tools-menu.png)

![The Plasma widget translating from English into Bulgarian](img/plasma-widget-panel.png)

![The Offline Translation page in KDE System Settings](img/system-settings-integrations.png)

Version 0.3.0 is out today. Mozilla published models for Belarusian, Tagalog and Uyghur, plus the missing English to Albanian and Azerbaijani to English directions, so Dragomand now covers 57 languages. The bigger change is that the language model packages no longer wait for a Dragomand release. A weekly job checks Mozilla's models and publishes new or updated packages, and they are reproducible. Language detection now knows Uyghur as well. Albanian, Basque, Bosnian, Galician, Icelandic and Malay can be translated but are not detected yet, so give the source language for them. There are also packages for openSUSE Tumbleweed on 64-bit ARM now, and the KDE front ends finally have documentation.

![The Language Pairs page in Krakoman, with installed and available pairs](img/krakoman-pairs.png)

For the developers: the project moved to zbus 6 and needs Rust 1.89 or newer. The D-Bus API is the same, and the dependency updates fix several security advisories. The full release notes are [on GitHub](https://github.com/VuteTech/dragomand/releases/tag/v0.3.0).

## Installation

There are packages for openSUSE (Tumbleweed, Slowroll, Leap 16.0), Fedora 44, Debian 13, Ubuntu 26.04 and Arch Linux, built on the openSUSE Build Service. On Tumbleweed it is:

```
sudo zypper addrepo https://download.opensuse.org/repositories/home:/blago:/dragomand/openSUSE_Tumbleweed/home:blago:dragomand.repo
sudo zypper refresh
sudo zypper install dragomand
```

The models are packages too, `dragomand-model-<code>`, for example `dragomand-model-bg`. For the weekly model updates, enable the timer with `systemctl --user enable --now dragomand-update.timer`. The commands for the other distributions are on the [install page](https://dragomand.l10n-bg.dev/install/).

Dragomand is GPL 3.0 or later and the development is sponsored by [Vute Tech](https://vute.tech). Bulgarian and English were the first pair working end to end, but every pair Mozilla publishes is in scope. Bug reports and pull requests are welcome!

# [>>GitHub page<<](https://github.com/VuteTech/dragomand)
