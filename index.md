---
layout: default
title: Home
nav_order: 1
permalink: /
---

## What is UTM?
UTM is a full-featured, open-source system emulator and virtual machine host built specifically for macOS, iOS, and iPadOS. Powered by QEMU, it brings desktop-grade virtualization and emulation to Apple devices without requiring a jailbreak on iOS or complex command-line setups on Mac.

Whether you want to run modern ARM operating systems at near-native speeds or emulate classic x86/PowerPC architectures, UTM lets you run Windows, Linux, macOS, and dozens of other operating systems side-by-side on your Mac, iPhone, or iPad.

### Key Capabilities
* **Full Virtualization & Emulation:** Run ARM64 operating systems natively using Apple's Hypervisor framework, or emulate x86_64, PowerPC, RISC-V, and other architectures via QEMU.
* **User-Friendly Interface:** Configure virtual hardware—including CPU cores, RAM, storage drives, network adapters, and display settings—through a clean, native SwiftUI interface.
* **Cross-Device Flexibility:** Carry your virtual machines between your Mac and iOS devices, or use pre-configured templates from the UTM Gallery to get started in minutes.

---

## How to Use This Documentation
This documentation is structured progressively, moving from initial installation and basic virtual machine setup to advanced hardware tweaks and troubleshooting. 

* **New to UTM?** We recommend reading the pages in order using the navigation menu on the left to build a solid understanding of how UTM works.
* **Looking for something specific?** Use the search bar at the top of the page to jump directly to a setting, error message, or operating system guide.

### Documentation Labels
Throughout these guides, you will see colored badges indicating platform compatibility or section status:

**macOS**{: .label .label-green } Indicates that the following section or instruction applies exclusively to UTM running on macOS. If accompanied by a version number (e.g., `macOS 13+`), it specifies the minimum macOS release required for that feature.

**iOS**{: .label .label-blue } Indicates that the following section or instruction applies exclusively to UTM running on iOS and iPadOS. A version number indicates the minimum iOS/iPadOS release required.

**WIP**{: .label .label-yellow } **Work in Progress.** These sections are actively being written or updated and may contain incomplete details subject to change.

**Deprecated**{: .label .label-red } **Outdated Feature.** These sections describe legacy functionality that is no longer recommended and may be removed in an upcoming UTM release.

---

## Community Support & Bug Reports
Need a hand setting up a virtual machine or ran into an unexpected error? Here is how to get help and contribute feedback:

* **General Questions & Setup Help:** If you have questions about installation, guest OS configuration, performance tuning, or general usage, join our active, community-run [Discord server][1]. Before posting, please take a moment to read and follow the server rules.
* **Reporting Bugs & Crashes:** If you encounter a reproducible bug or application crash, please check our [GitHub Issues tracker][2] first to see if the problem has already been reported. 
  * If no existing issue matches yours, open a new report using the official issue template.
  * To help maintainers diagnose the problem quickly, always include your exact [UTM version]({% link advanced/version.md %}), your host device model and OS version, your VM configuration details, and any relevant crash or debug logs.: https://discord.gg: https://github.com
