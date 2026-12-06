---
title: "FyshOS v0.1 - the first Fyne desktop distribution makes a splash"
slug: "fyshos-0.1"
date: 2026-12-06 10:00:00+0000
header_img: blog
---

This week saw the release of [FyshOS v0.1](https://github.com/FyshOS/fyshos/releases/tag/v0.1),
the first release of any Linux distribution with a desktop built on Fyne.
From the login screen to the file manager to the games, everything you see is written in Go with the Fyne toolkit.
The response has been far bigger than anyone expected, so this post is a look at what shipped,
who has been talking about it, and why this is important for the whole Fyne community.

## A complete desktop, built with Fyne

FyshOS set out to answer a question: can a modern desktop be built from the ground up in a single, approachable language?
With v0.1 the answer is yes - it boots, it installs, and you can try it today.
On top of a solid Debian foundation you will find:

* **Tyde**, the desktop environment (formerly FyneDesk, which [reached 0.5 last month](/blog/2026/11/23/tyde-0.5/)), and **Fin**, its login manager
* **Everyday apps** including Fyles (files), FyneTerm (terminal), Surfy (web browser), Slydes (presentations), a text editor, calculator and movie player
* **Games** such as Solitaire, Mines, Fong, Tidebreaker, Elemental, Starbreaker and Froggy
* **Developer tools in the box** - the Go toolchain, the Fyne tools and the Apptrix app editor, so the system you are using is also the system you can extend
* **Local AI tooling** on 64-bit systems, with the [Kronk model server](https://kronkai.com) from Ardan Labs runner pre-installed

There are images for 64-bit PCs, 64-bit Arm and 32-bit PCs, each with a live mode so you can explore before installing.
The one piece that is not yet Fyne is the installer - that is being worked on!

## The world noticed

A 0.1 release from a new distribution would normally slip by quietly. This one did not.

**DistroWatch** ranked [FyshOS](https://distrowatch.com/fyshos) as the **5th most popular distribution of the week**.
For a first release to sit in the top five, among projects with decades of history and huge communities, is remarkable.

**The Register** published
["FyshOS 0.1: A first glimpse of Tyde's all-new, all Go desktop"](https://www.theregister.com/os-platforms/2026/12/04/fyshos-01-a-first-glimpse-of-tydes-all-new-all-go-desktop/5314728),
in which Liam Proven described the desktop as "quite functionally complete" and noted that
"it's relatively rare to see completely new independent desktops appear".
The article closes by placing it alongside other new desktops written in modern languages: "Tyde joins good company."

**Linuxiac** covered the release in
["New Debian-Based FyshOS Takes a Different Approach to the Linux Desktop"](https://linuxiac.com/new-debian-based-fyshos-takes-a-different-approach-to-the-linux-desktop/),
highlighting the choice to build a new desktop "rather than adopting an established desktop environment such as GNOME, KDE, or Xfce"
and the aim of a single language and toolkit "making the software stack easier for developers to understand, maintain, and extend."

The news has since been picked up by many more sites and translated into several languages,
and the conversation is continuing across forums and social media.

## Why this matters for Fyne

Fyne has always been about making it easy to build great looking apps that work everywhere.
A full operating system is about the most demanding test of that idea you could design:
a window manager and compositor, a login manager, a terminal, a browser, a file manager,
settings, games and more, all sharing one toolkit and all needing to work together every day.

Seeing that hold up under the eyes of the wider Linux community tells us a few things:

* **Fyne is ready for big projects.** Not only individual apps, but a whole desktop of them.
* **One language, top to bottom, is a real advantage.** Anyone who can write a Fyne app can read and change any part of their desktop.
* **Every Fyne app has a new home.** Apps built by this community are first-class citizens on FyshOS, and many of the [200+ open source Fyne apps](/blog/2026/03/08/200-open-source-apps/) will feel right at home.

It is also a reminder of how far a community project can go.
As the coverage pointed out, this did not appear overnight - parts of this desktop have been in development for years,
built on top of every improvement that contributors have made to Fyne along the way.

## It is a 0.1 - and that is the exciting part

Reviewers were fair in pointing out that this is an early release with rough edges.
A desktop written in one language, by a community that can read and change every part of it, can move quickly - and that is the plan.

## Try it, and tell us what you think

Head to [fyshos.com/download](https://fyshos.com/download/) to grab an image, write it to a USB stick and boot into the live session.
If you try FyshOS then please let the team know what worked and what did not through the
[issue tracker](https://github.com/FyshOS/FyshOS/issues) - every report shapes what comes next.

A huge thank you to everyone who has contributed to FyshOS, Tyde and Fyne, to the journalists who took the time to try it out,
and to everyone who downloaded, booted and shared it this week.
If you would like to get involved, come and say hello on the Fyne discord or the Gophers Slack.
