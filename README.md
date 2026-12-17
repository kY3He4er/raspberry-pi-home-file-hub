# Raspberry Pi Home File Hub

> **Project status:** MVP complete and ready for publication. The system is operational across Linux desktop, Linux laptop and iPhone. Backup/versioning is intentionally deferred until a larger and independent storage target is available.

## Executive summary

I converted an older Raspberry Pi 3 into a compact, always-on home file and synchronization hub using existing hardware and open-source services.

The final system provides:

- authenticated SMB file sharing on the home network;
- bidirectional Obsidian synchronization across two Linux machines and an iPhone;
- private remote administration through Tailscale without router port forwarding;
- SSH access using ED25519 keys with password authentication disabled;
- Taildrop for simple file transfer from mobile devices;
- a lightweight 3.5-inch status display showing system and service health;
- automatic recovery of core services after normal reboot.

The project was deliberately kept lightweight. Rather than turning the Raspberry Pi into a full NAS or desktop system, I treated it as a focused infrastructure node with a small attack surface and clear acceptance criteria.

## Project at a glance

| Item | Result |
| --- | --- |
| Role | Project owner, planner, implementer and tester |
| Timeline | October–December 2026 |
| Platform | Raspberry Pi 3 Model B Rev 1.2 |
| OS | Raspberry Pi OS Lite / Debian 13, 64-bit |
| Primary storage | USB flash storage, ext4 |
| File sharing | Samba |
| Synchronization | Syncthing |
| Remote private network | Tailscale |
| Remote administration | OpenSSH |
| iPhone sync client | Möbius Sync |
| Display | 3.5-inch SPI status panel |
| Core infrastructure cost | Existing hardware; small one-time iOS app unlock |
| Final state | MVP complete |

## 1. Problem

I wanted a simple home file hub that would stay online continuously without requiring a full desktop PC, cloud storage dependency or manually copied Obsidian files.

The existing Raspberry Pi was underused and still had an old small SPI touchscreen attached. Previous display-oriented setups relied on legacy framebuffer/X11 tooling that was increasingly awkward on a modern Debian-based system.

The goal therefore became broader than simply "make the screen work": build a small, maintainable headless infrastructure node and reuse the display only as a status panel.

## 2. Objectives

The MVP had five practical objectives:

1. Run the Raspberry Pi headlessly and administer it remotely.
2. Provide persistent USB-backed storage and authenticated LAN file sharing.
3. Synchronize an Obsidian vault between Linux clients and iPhone.
4. Provide secure remote access without exposing SMB or Syncthing directly to the public internet.
5. Produce a small operational dashboard and document the system well enough to maintain it later.

A separate requirement was to validate the system through actual acceptance tests rather than treating "service is running" as sufficient evidence.

## 3. Final architecture

```txt
                         Private Tailnet
          ┌─────────────────────────────────────┐
          │                                     │
   Linux desktop                         Linux laptop
   Obsidian + Syncthing                  Obsidian + Syncthing
          │                                     │
          └────────────── Syncthing ────────────┘
                          │
                    ┌─────▼─────┐
                    │  pi-hub   │
                    │ Raspberry │
                    │   Pi 3    │
                    └─────┬─────┘
                          │
                 /srv/storage (ext4)
                  ├── obsidian
                  ├── share
                  └── backup
                          │
                     USB storage

Home LAN:
Linux clients ── SMB ──> /srv/storage/share

iPhone:
Möbius Sync ── Syncthing-compatible sync ──> Obsidian
Taildrop ── Tailscale ──> pi-hub

Remote administration:
Linux clients ── Tailscale ── SSH keys ──> pi-hub
```

The Raspberry Pi is the always-on coordination point, but each Obsidian client keeps a local copy of the vault. This avoids turning normal note editing into a network-filesystem dependency.

## 4. Implementation

### 4.1 Headless baseline

The Raspberry Pi was rebuilt with Raspberry Pi OS Lite / Debian 13 instead of trying to preserve the old GUI-based installation.

The final baseline uses:

- no desktop environment;
- SSH for administration;
- systemd-managed services;
- Wi-Fi/LAN connectivity;
- a minimal service set appropriate for the limited CPU and RAM of the Raspberry Pi 3.

Two consecutive reboot tests confirmed that the Pi returns to an operational headless state without manual intervention.

### 4.2 Persistent USB storage

The existing USB drive still contained an old Linux installer layout. It was repartitioned and reformatted as a single ext4 filesystem.

The storage layout is:

```txt
/srv/storage/
├── obsidian/
├── share/
└── backup/
```

The filesystem is mounted by UUID through `/etc/fstab` with `noatime` to reduce unnecessary writes.

The project also caught and corrected a duplicate-mount condition caused by combining an initial manual mount with a later `mount -a`. The final state is a single persistent mount.

### 4.3 Samba file sharing

Samba provides authenticated file sharing for normal LAN file exchange.

The effective share design is intentionally simple:

```txt
[share]
   path = /srv/storage/share
   browseable = yes
   read only = no
   guest ok = no
   valid users = <authorized-smb-user>
   create mask = 0664
   directory mask = 0775
```

A write test from Linux created a file through SMB with the expected ownership and permissions on the Raspberry Pi.

SMB is not exposed through router port forwarding.

### 4.4 Obsidian synchronization with Syncthing

Syncthing runs as a user service on the Raspberry Pi and on both Linux clients.

The central folder on the Pi is:

```txt
/srv/storage/obsidian
```

The folder is configured as bidirectional Send & Receive synchronization.

The iPhone uses Möbius Sync to connect the same Obsidian vault through its external-folder integration.

An important design choice was to keep the Syncthing GUI on the Raspberry Pi bound to loopback. Administrative access to it is performed through an SSH tunnel instead of exposing the GUI directly.

### 4.5 Conflict handling test

A deliberate synchronization conflict was created by:

1. synchronizing a baseline file to two Linux clients;
2. stopping Syncthing on both clients;
3. editing the same file independently on each machine;
4. starting synchronization again.

Syncthing preserved both versions by creating a `.sync-conflict-*` file rather than silently overwriting one edit.

This test provided concrete evidence that the chosen workflow handles simultaneous edits in a recoverable way.

### 4.6 3.5-inch status display

The old SPI touchscreen was repurposed as a status-only display rather than a desktop interface.

A modern DRM/KMS-compatible `piscreen` overlay replaced the legacy framebuffer/X11 approach. The display is rotated for the physical installation and the Linux virtual console is used directly.

A lightweight systemd service renders a dashboard containing:

- IP address;
- uptime;
- CPU temperature;
- RAM usage;
- storage utilization;
- Samba state;
- Syncthing state;
- SSH state;
- Tailscale state.

Console blanking was disabled so the display remains useful as an always-on appliance panel.

## 5. Remote access and security

Remote access is provided by Tailscale. No public router port forwarding is required.

The tailnet includes the Raspberry Pi, Linux desktop, Linux laptop and iPhone.

Security controls implemented:

- Tailscale Device Approval enabled;
- Tailscale Grants configured to restrict access within the private tailnet;
- no public SMB exposure;
- no public Syncthing GUI exposure;
- Syncthing GUI on the Pi remains loopback-only;
- SSH uses ED25519 public-key authentication;
- SSH password authentication disabled;
- root SSH access is restricted to public-key authentication;
- separate client keys are used for Linux machines;
- sensitive identifiers, keys and credentials are intentionally excluded from public documentation.

The effective SSH policy was validated as:

```txt
permitrootlogin without-password
pubkeyauthentication yes
passwordauthentication no
```

Remote connectivity was tested from outside the home LAN. Tailscale successfully reached the Raspberry Pi, and SSH access worked through the tailnet using public-key authentication.

Taildrop was also validated from iPhone to the Raspberry Pi.

## 6. Validation and acceptance evidence

| Test | Result |
| --- | --- |
| Headless boot | Passed |
| Two consecutive normal reboots | Passed |
| USB automount after reboot | Passed |
| Storage writable with expected permissions | Passed |
| Samba authenticated read/write from Linux | Passed |
| Syncthing Pi ↔ desktop | Passed |
| Syncthing Pi ↔ laptop | Passed |
| Syncthing Pi ↔ iPhone | Passed |
| Deliberate Syncthing conflict test | Passed |
| Status display | Passed |
| Tailscale connectivity outside home LAN | Passed |
| SSH over Tailscale with public key | Passed |
| Taildrop iPhone → Pi | Passed |
| SSH password authentication disabled | Passed |
| Public port forwarding required | No |

### Accepted residual test gap

One planned failure-mode test was not executed: booting the Raspberry Pi with the USB data drive physically absent.

This is recorded as a residual validation gap rather than silently marked as passed. It does not block the current MVP because normal reboot, automount and service recovery have already been validated, but it remains a useful maintenance test for a future iteration.

## 7. Problems encountered and decisions

### Legacy display stack

**Problem:** old LCD helper scripts depended on legacy framebuffer/X11 behavior and were unreliable on the current Debian-based system.

**Decision:** remove the GUI requirement and use the screen only as a DRM/KMS-backed status console.

**Result:** simpler system, lower resource usage and a more appropriate role for the small display.

### Duplicate USB mount

**Problem:** the storage filesystem appeared mounted twice after an initial manual mount followed by `mount -a`.

**Decision:** unmount both instances and let the persistent `fstab` entry become the single source of truth.

**Result:** clean, repeatable storage state.

### Syncthing GUI port assumption

**Problem:** a Linux client did not expose its GUI on the expected default port.

**Decision:** inspect the systemd journal instead of assuming the default.

**Result:** the actual dynamically configured local GUI port was identified immediately.

### iOS synchronization

**Problem:** iOS does not provide an official Syncthing client with the same integration model as Linux.

**Decision:** use Möbius Sync and its external-folder support for the Obsidian vault.

**Result:** the iPhone participates in the same synchronization workflow.

### Backup and versioning scope

**Problem:** the current USB storage is small, and a backup placed on the same physical device would not protect against hardware failure.

**Decision:** explicitly defer file versioning and independent backup instead of implementing a misleading "backup" on the same medium.

**Result:** the MVP remains simple and honest about its durability limits.

## 8. Outcome

The Raspberry Pi now operates as a small home infrastructure appliance rather than an experimental desktop.

It provides:

- centralized but lightweight file exchange;
- reliable multi-device Obsidian synchronization;
- private remote administration;
- mobile file transfer through Taildrop;
- clear visual service monitoring;
- reproducible boot behavior;
- documented operational and security decisions.

The project met the active MVP objectives while remaining within the constraints of old hardware and minimal additional cost.

## 9. Known limitations and future improvements

The current MVP intentionally leaves several improvements for a later iteration:

- replace the small/old USB flash drive with larger and more reliable storage;
- add an independent backup destination;
- enable Syncthing versioning when storage capacity makes it worthwhile;
- perform a delete-and-restore recovery test;
- validate boot behavior with the USB storage physically absent;
- optionally move primary data storage to an SSD;
- continue monitoring the practical limitations of background synchronization on iOS.

These items are maintenance and resilience improvements rather than blockers for the current functional MVP.

## 10. Lessons learned

### Validate outcomes, not just processes

A running service is not the same as a working system. Reboot tests, write tests, remote-access tests and the deliberate synchronization-conflict test produced much stronger evidence than service status alone.

### Sync is not backup

Syncthing protects availability across devices but also propagates mistakes. Treating synchronization and backup as separate concerns prevented a false sense of resilience.

### Small systems benefit from scope discipline

The Raspberry Pi 3 is old hardware, but it is adequate when the workload is deliberately narrow. Removing the GUI and avoiding heavy services mattered more than hardware upgrades for this use case.

### Logs beat assumptions

Several troubleshooting steps were resolved by checking actual service state and logs rather than relying on default ports or expected behavior.

### Security was easier when designed around private networking

Using Tailscale avoided exposing SMB or administrative services to the public internet. Device Approval, Grants and key-only SSH then reduced the remaining access surface without adding a traditional VPN gateway.

## 11. Skills demonstrated

This project demonstrates practical experience with:

- Linux administration;
- Raspberry Pi and ARM Linux;
- storage partitioning and ext4;
- persistent mounts and `fstab`;
- Samba/SMB;
- Syncthing;
- systemd user and system services;
- SSH key management;
- Tailscale private networking;
- access control and service hardening;
- troubleshooting with logs and command-line diagnostics;
- acceptance testing;
- technical documentation;
- scope control and project closeout.
