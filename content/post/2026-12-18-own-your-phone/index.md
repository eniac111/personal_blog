---
title: "Own Your Phone, and why the EUDI wallet worries me"
author: "Blagovest Petrov"
date: 2026-12-18T15:20:00+02:00
description: "The Own Your Phone campaign wants a legal right to unlock every smartphone and to run any OS on it. With the EU Digital Identity Wallet coming at the end of 2026, this matters more than ever: an EU ID that works only on Google and Apple devices is not sovereign."
tags:
  - "Linux"
  - "Open Source"
  - "Mobile"
  - "Maemo"
  - "Privacy"
  - "EU"
categories:
  - "Programming"
---

![Own Your Phone](img/own-your-phone-banner.png)

Today KDE Eco [published a guest post](https://eco.kde.org/blog/2026-12-18-own-your-phone/) about a new campaign called **Own Your Phone**. The idea is simple and, honestly, it should have been the law years ago: every smartphone sold in the EU should have an unlockable bootloader where you can put your own keys, closed hardware attestation should not be used to lock people out, and the software should be repairable. They are preparing a European Citizens' Initiative, so if you are an EU citizen, go and check it out. They also need people from seven member states for the citizens' committee.

# [>>ownyourphone.org<<](https://www.ownyourphone.org/en)

You may have noticed the new button on the right side of the blog. That's for them :)

Why do I care so much? Remember the Nokia N900? A real computer in the pocket. Root terminal, apt-get, no "permission" from anyone. That spirit is still alive in [Maemo Leste](https://maemo-leste.github.io/) and I contribute to it from time to time. I also support [postmarketOS, which is now called Nura](https://nura.eco/). Their mission is literally "to extend the life of consumer electronics", and they do it. Phones that the vendor dropped after two Android updates are running a mainline Linux kernel there.

The problem is that the hardware is getting less and less ours. A lot of new phones come with locked bootloaders. Some of the vendors allow unlocking, but only after you ask them nicely, wait some days and lose the warranty. And even if you manage to unlock it and install something else, the apps start to refuse to work. Banking apps, payment, the government apps. They check Google Play Integrity (or Apple's App Attest on the other side) and if your phone is not "certified" by Google, you are out. It doesn't matter that your system is more secure and up to date than the stock Android from 2021 that the vendor abandoned. GrapheneOS people have been yelling about this for years.

## The EUDI wallet

And now comes the big one. By the end of 2026 every member state must offer at least one [EU Digital Identity Wallet](https://ec.europa.eu/digital-building-blocks/sites/display/EUDIGITALIDENTITYWALLET). This is supposed to be our ID card in the phone. Proving your age, signing documents, logging in to public services, opening a bank account, probably even more things in the next years.

The reference implementations are on [GitHub](https://github.com/eu-digital-identity-wallet) and they are open source, which is nice. But look at them: one Android app and one iOS app. Nothing else. The Architecture Reference Framework says that wallet providers should "preferably" distribute the wallet through the official app store of the OS. Italy's IT-Wallet already talks about Play Integrity and App Attest. There is a [long discussion](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/discussions/580) about not forbidding alternative Android systems, and the answer from the EU side was more or less "the ARF doesn't mandate the app stores, we'll take your feedback into account". That's not a guarantee. In the end every member state will build their own wallet, and I'm pretty sure that most of them will take the easy way: Google Play, App Store, device attestation from Google and Apple, done.

Think about what this means. The EU is spending huge efforts (and money) on "digital sovereignty". At the same time, the identity of 450 million Europeans will work only on devices which were approved by two American companies. If Google decides that your phone is not good enough, you can't prove who you are to your own government. If some day there is a political reason for a US company to cut a country, or a person, off from its services, there is a kill switch for the European ID. And there is no way to run your digital ID on Maemo Leste, Nura, Sailfish, Ubuntu Touch, Mobian or anything that is not Google or Apple. Not even on GrapheneOS, which is probably the most secure phone OS that you can get.

This is not sovereign. This is outsourcing of our identity to Mountain View and Cupertino.

The security argument doesn't work for me either. The wallet keys should live in a secure element and be checked with a proper, open attestation that any OS can implement. That's possible, the hardware exists. Asking Google "is this phone stock?" doesn't tell you if the phone is secure. It only tells you if the phone is obedient.

That's why Own Your Phone matters. If we have the right to unlock our phones and if closed attestation is banned, the EUDI wallet (and the banking apps) will have to work on systems like Maemo Leste and Nura. If not, in five years you will need a Google account to be a European citizen.

So, go to [ownyourphone.org](https://www.ownyourphone.org/en), leave your email, translate the site to your language on [Weblate](https://translate.codeberg.org/projects/own-your-phone/), share it. And if you have an old phone in the drawer, try to put Nura or Maemo Leste on it. You'll be surprised :)
