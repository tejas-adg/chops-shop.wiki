# Chop’s Shop Operating System

**A computer that feels like a room you want to spend time in.**

Chop’s Shop is an independent operating system project for Raspberry Pi 5. The intended experience is one bootable microSD image: after the Pi starts, the violet screen stays in view as the stars appear and Chop enters the room. The same room holds the Workbench, the sky and the instruments.

## What you can use now

[v1.0.7 · Violet Before the Stars](https://github.com/tejas-adg/chops-shop/releases/tag/v1.0.7) is a source release of the working graphical preview. You can run it in an existing graphical session or in a Cage kiosk session on Raspberry Pi OS Lite. The release includes the optional violet Cage patch, but does not install the home Pi’s boot sequence or a system service. There is no public bootable Chop’s Shop image yet.

## What the complete image would do

1. Raspberry Pi firmware starts the board and loads the system on the microSD card.
2. Raspberry Pi OS Lite provides Linux, drivers and system packages.
3. Chop’s Shop controls its own presentation: the intro, the violet handoff, Chop’s entrance, the shared sky and Workbench, and the closing spotlight.

The planned image combines this base and our additions in one file. The [source repository](https://github.com/tejas-adg/chops-shop) tracks the parts we maintain. The build would fetch upstream components separately, rather than checking a second copy of the base OS or the kernel into our history. Read [Boot and process boundaries](https://github.com/tejas-adg/chops-shop/wiki/Boot-and-Process) for the shipped process and the planned boundary.

## Naming and attribution

Chop’s Shop Operating System is the full name; Chop’s Shop is the short name. Atelier OS belongs to the [design history in Diary After Dark](https://github.com/tejas-adg/tejas-adg/wiki/Atelier-OS-A-Room-to-Make-Things-In).

Chop’s Shop is based on Raspberry Pi OS Lite. It is independent and is not affiliated with or endorsed by Raspberry Pi Ltd. Raspberry Pi is a trademark of Raspberry Pi Ltd.
