<h1 align="center">Anydesk Enterprise 9 - Remote Desktop and IT Support Tool for Windows 10/11</h1>

<p align="center"><i>Anydesk Enterprise 9 is a remote desktop access application from AnyDesk Software GmbH, built for IT support teams that manage Windows machines at scale. It combines unattended access, session recording, address book management and two-factor authentication in one client. Helpdesk staff, system administrators and managed service providers are the people who tend to rely on it.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-8957e5?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Anydesk Enterprise 9 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://warm-site-575.github.io/anydesk-enterprise-9/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Anydesk Enterprise 9

Anydesk Enterprise 9 is a remote desktop access tool that lets one computer view and control another over the network or the internet. It comes from AnyDesk Software GmbH, the German company behind the widely used AnyDesk remote access client. What separates the Enterprise edition from the free and consumer tiers is the management and compliance layer: unattended access for machines that must be reachable without someone sitting in front of them, session recording for audit trails, a shared address book, and two-factor authentication for connections.

The program was built for the everyday reality of IT support, where a technician may need to reach a workstation in another building, a server in a data center, or a laptop belonging to a remote employee. On Windows 10 and 11 it runs as a normal desktop application and coexists with the rest of the support toolkit, including ticketing systems, password managers and endpoint security agents. It handles the connection, the session and the record of that session so the team does not have to stitch those pieces together by hand.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1 GHz dual-core | 2 GHz quad-core or better |
| RAM | 2 GB | 4 GB or more |
| Network | 1 Mbps broadband connection | 10 Mbps or faster, wired where possible |
| Storage | 200 MB free disk space | 1 GB free for session recordings and address book data |
| Product-specific | An AnyDesk Enterprise license key | Named-user licenses with two-factor authentication enrolled |

## What It Does

* Connects to remote Windows machines by AnyDesk address or alias, rendering the remote desktop in a window on the local screen.
* Grants unattended access to licensed computers so a technician can log in without a person at the far end accepting the request.
* Records remote sessions to video or log files for later review and compliance evidence.
* Organizes frequently reached machines into a shared address book with groups, tags and contact details.
* Enforces two-factor authentication on incoming and outgoing connections so a password alone is not enough.
* Transfers files between the local and remote machine through a dedicated file transfer panel inside the session.
* Manages license assignments and permission profiles from the Enterprise administration area.

## Why It's Useful

The hardest part of supporting a Windows fleet is reaching the machine that has the problem. A spreadsheet file that will not open, a printer that has gone missing, a login that loops back to the sign-in screen: these are trivial to fix at the desk and painful to diagnose over the phone. Anydesk Enterprise 9 collapses that distance, letting a technician see the actual screen and click the actual buttons instead of describing them.

Unattended access changes the shape of an IT shift. Servers, kiosks and remote-office PCs can be reached on a schedule or in response to an alert without waiting for a user to be present or to read out a connection code. That matters for patching windows, overnight maintenance and any machine that is supposed to stay available when nobody is standing next to it.

Session recording and two-factor authentication solve a quieter problem: proving what happened. When a support session touches a finance workstation or a machine holding regulated data, a recorded log turns an unwitnessed action into something reviewable. Two-factor authentication keeps a leaked password from becoming a leaked desktop. For teams that already use a ticketing tool, these records slot into the existing audit process rather than running alongside it.

## Getting Started

1. Download the Anydesk Enterprise 9 installer from the official AnyDesk download page and run it, accepting the default installation path unless your team has a standard one.
2. Launch AnyDesk from the Start menu and enter your Enterprise license key when the activation prompt appears.
3. Open Settings > Security and enable two-factor authentication, then scan the QR code with your authenticator app.
4. Open Settings > Security > Unattended Access and set a strong password so this machine can be reached without a person present.
5. Open the address book, add a second test machine by its AnyDesk address, and start a session to confirm the connection and recording both work.

## Common Tasks

**Reach an unattended office PC.** Open the address book, select the machine, and double-click its entry. The session opens without a prompt on the remote side because unattended access is already configured there.

**Record a compliance-sensitive session.** Before connecting, open Settings > Security and confirm recording is set to record automatically or prompt per session. When the session window opens, accept the recording notice and the file is saved to the configured folder when the session ends.

**Add a new colleague to the address book.** Open the address book panel, choose New Contact, and enter the person's name and AnyDesk address. Assign the contact to the right group so permissions and visibility follow your team's structure.

**Enforce 2FA for a whole team.** Sign in to the AnyDesk administration area, open the security policy for the organization, and toggle two-factor authentication to required. Each user then enrolls an authenticator on next login.

## FAQ

### Can Anydesk Enterprise 9 connect to machines running the free AnyDesk client?
Yes. A licensed Enterprise client can connect to any machine running a compatible AnyDesk build, though the Enterprise-only features such as unattended access and recording require the licensed side to be configured.

### Where are recorded sessions stored by default?
Recordings are saved to the path set under Settings > Security > Recording, which defaults to the user's Videos folder. The location can be changed to a shared drive or a folder covered by your backup policy.

### Does Anydesk Enterprise 9 support multiple simultaneous sessions?
The number of concurrent sessions depends on the license tier and the permissions assigned to each user. Standard Enterprise seats typically allow one active outgoing session per user at a time.

### What happens to unattended access if the license expires?
Unattended access stops working for machines that relied on the Enterprise license, and connections fall back to manual acceptance. Re-activating the license key restores the unattended configuration without re-enrollment.

## Notes

AnyDesk and Anydesk Enterprise are trademarks of AnyDesk Software GmbH. This page is an independent informational write-up and is not published by or affiliated with AnyDesk Software GmbH. Feature availability and licensing terms are set by the vendor.