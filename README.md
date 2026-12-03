<h1 align="center">Beyondtrust Privileged Remote Access - Secure Remote Session Management for Windows 10/11</h1>

<p align="center"><i>Beyondtrust Privileged Remote Access is a privileged access management platform that brokers, controls, and audits remote sessions to critical systems. IT administrators and managed service providers use it to give technicians and vendors temporary access without handing over standing credentials.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-8957e5?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Beyondtrust Privileged Remote Access on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://merge-server.github.io/beyondtrust-privileged-remote-access/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Beyondtrust Privileged Remote Access

Beyondtrust Privileged Remote Access is a privileged remote access platform from BeyondTrust that sits between the people who need to reach a sensitive system and the system itself. Unlike ordinary remote desktop tools that hand out a password and hope for the best, it brokers each session through a controlled gateway, injects credentials the user never sees, and records what happened for later review.

The product was built for environments where remote access is a daily necessity but unmanaged credentials are a liability: server rooms, point-of-sale estates, industrial control networks, and client sites supported by an MSP. On Windows 10 and 11 it runs alongside your existing directory, ticketing, and endpoint tools, acting as the checkpoint that every privileged session passes through rather than replacing the software already installed on the machine.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit, version 21H2) | Windows 11 (64-bit, current release) |
| CPU | 2 cores, 2.0 GHz | 4 cores, 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | 10 Mbps sustained link to the appliance | 100 Mbps with under 100 ms latency |
| Storage | 500 MB for the client and logs | 2 GB on a fast local drive for session logs |
| Directory | Local accounts or workgroup | Active Directory or Entra ID integration |

## What It Does

* Brokers remote desktop and SSH sessions through a central appliance so endpoints are never exposed directly to the internet.
* Injects privileged credentials into sessions at launch, keeping passwords and keys out of the technician's hands.
* Records screen activity, keystrokes, and file operations for every session and stores the recordings for audit review.
* Enforces file transfer rules that can allow, block, or require approval for uploads and downloads during a session.
* Applies access policies by user, group, asset, and time window so a vendor's reach expires when the job does.
* Coordinates approvals and session requests through email or ticketing so access is granted deliberately rather than assumed.
* Reports on who accessed what and when, feeding the logs into SIEM or compliance evidence stores.

## Why It's Useful

A shared administrator password is the quiet failure mode of most IT teams. Once three people know it, nobody knows who did what, and a departed contractor still has the keys. Brokering sessions through Privileged Remote Access means the technician connects, the platform supplies the password, the session is recorded, and the credential is rotated afterward without anyone coordinating a change window by hand.

Vendors and outside support are the second headache. Giving a third-party engineer a VPN account and a local admin login is a standing risk that lasts long after the ticket closes. Time-bound access policies and approval workflows limit that exposure to the actual appointment, and the recording gives you something concrete to review if a change goes wrong.

File movement during support calls is the third. Copying a database dump or a config file across a session is often the fastest way to solve a problem and also the fastest way to leak data. Transfer controls and approval prompts put a deliberate decision between a technician and a bulk download without slowing down routine troubleshooting.

## Getting Started

1. Download the Windows client installer from the BeyondTrust download portal and run it, accepting the default install path.
2. Launch the client and enter the appliance URL supplied by your administrator to register the endpoint.
3. Open Settings > Session and confirm the recording and file transfer policies match your organization's defaults.
4. Request your first session from the Access Console by selecting an asset, choosing a reason, and submitting for approval.
5. Once approved, connect, complete the task, and close the session. Confirm the recording appears under Reports > Session History.

## Common Tasks

**Start a brokered session to a server.** Open the Access Console, pick the target asset from the list, enter a reason and ticket number, and submit. After approval the session opens with credentials injected automatically.

**Approve a vendor's access request.** Open the Approvals queue, review the requester, asset, and stated purpose, then approve for the requested window or shorten it. The vendor is notified and the session begins recording immediately.

**Block a file download mid-session.** Open Policies > File Transfer, set the direction to Download and the action to Deny for the relevant user group, and save. Active sessions pick up the change at the next transfer attempt.

**Review a recorded session.** Open Reports > Session History, filter by user or asset, and select the session to play back the screen recording alongside the keystroke and transfer log.

## FAQ

### Can a technician see the password being injected into a session?
No. Credential injection happens inside the brokered connection, so the password is never rendered on the technician's screen or stored in the local client.

### What happens to an active session when the approval window expires?
The platform terminates the session at the end of the approved window and logs the closure, along with any unsaved work warning shown to the user beforehand.

### Does the Windows client work when the endpoint has no direct internet route?
Yes, provided the endpoint can reach the appliance through an internal jump host or the configured relay. The client only needs a route to the appliance, not to the target asset.

### Are session recordings stored locally on the Windows machine?
Recordings are stored on the appliance by default. Local caching can be enabled for offline review, but the authoritative copy remains server-side.

## Notes

Beyondtrust Privileged Remote Access is a commercial product of BeyondTrust Corporation. Windows is a trademark of Microsoft Corporation. Feature availability and interface details vary by appliance version and licensing tier.