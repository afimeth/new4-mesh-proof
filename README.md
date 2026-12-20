# new4-mesh-proof

Runnable evidence that one agent surface can reach and operate a heterogeneous personal device mesh —
and an honest record of what broke when the devices were rebooted.

`bin/new4-health` performs a **real operation** on every capability (not a ping) and writes a timestamped
JSON receipt to `receipts/`. Identifiers (IPs, usernames, serials) are kept in a local config outside the repo
and masked in receipts.

## The mesh

```
                    ┌──────────── agent surface (Claude Code / CLI agents) ────────────┐
                    │                         workstation (control)                            │
                    └───────┬───────────────┬───────────────┬───────────────┬──────────┘
              Tailscale + SSH (sudo)        │ ADB/Tailscale  │ ADB/Tailscale │ SSH → USB/CoreDevice
          ┌──────────┬──────┴───┬────────┐  │                │               │
        mini-node   server-node    gpu-node  console-node Android-phone (Android 10) TV box       mini-node ── iPhone 12 Pro
     (mini PC)   (laptop)  (laptop)  (PS4)                    (Android TV)            (iOS, USB)
     LM Studio   Ollama               cold store
```

| Capability | Transport | Check performed |
|---|---|---|
| 5 Linux nodes (+1 laptop kept offline by choice) | Tailscale + SSH | `sudo -n true`, kernel, uptime |
| Android phone, Android TV box | ADB over Tailscale | `adb shell` model + uptime |
| iPhone 12 Pro | USB on mini-node, pymobiledevice3 tunneld | lockdown info + developer-service screenshot |
| Local inference | SSH → localhost endpoint | model list from Ollama / LM Studio |

Model servers stay bound to localhost (or the tailnet); remote use goes through the authenticated SSH mesh.
This is **task-level** distribution: different jobs go to different nodes. It is **not** a single model sharded
across GPUs — that is not claimed here.

## Experiment F2 — do capabilities come back after a cold reboot, untouched?

Rebooted mini-node, the Android phone and the TV box at 07:43:28Z on 2026-11-19 and measured.

| Receipt | Result | What happened |
|---|---|---|
| `…074310Z-baseline` | 11/11 | Before reboot |
| `…074412Z-after-reboot-early` (T+44s) | 7/11 | Devices still booting |
| `…074451Z-after-reboot-T+2m` | 8/11 | mini-node + LM Studio back |
| `…074650Z-after-reboot-T+3m` / `…074733Z-…-T+4m` | 9/11 | **Phone ADB and iPhone did not recover on their own** |
| `…074856Z-after-fix-tunneld-unit` | 10/11 | tunneld moved from a manual process to a systemd unit |
| `…075001Z-after-fix-android-phone-usb` | 11/11 | Phone: one USB `adb tcpip 5555` |
| `…075144Z-mini-node-reboot-tunneld-unit` | 11/11 | **Second mini-node reboot: SSH back in ~25s, iPhone back with no human action** |

Root causes found:
1. **iPhone** — the iOS developer tunnel ran as a hand-started process. Fixed with a systemd unit; verified by reboot.
2. **Android 10 phone** — network ADB resets on reboot and Tailscale did not auto-connect. Without root there is
   no persistent fix on Android 10; it needs one USB `adb tcpip` (or Wireless debugging on Android 11+).

**console-node was deliberately not rebooted**: it boots Orbis OS first and needs a manual switch to Linux on a
connected screen, so it is a known non-self-recovering node by design.

The TV box recovered on its own (a stale ADB client connection on the controller had to be reset — a controller
bug, now noted).

## What this does and does not prove

| Claim | Status |
|---|---|
| One agent surface reaches 5 Linux nodes with root, 2 Android devices, 1 iPhone | **Measured** (receipts) |
| Linux nodes, TV box and iPhone recover from cold reboot without human action | **Measured** |
| Android 10 phone recovers without human action | **Fails** — known limit above |
| Task-level routing across local and cloud models | Demonstrated in use; not benchmarked |
| Single-model multi-GPU sharding | **Not claimed** |
| Inference throughput / latency | **Not measured** |
| Durable workflow resume after crash (work IDs, checkpoints) | Not covered by this repo |

## Run it

```bash
cp nodes.example.json ~/.config/new4-health.json   # fill in your hosts
./bin/new4-health --label baseline
```

Requires SSH aliases with key auth, `adb`, and pymobiledevice3 on the host the iPhone is plugged into.

---
Built with Claude Code as the operator; I own the design, the experiment and the reading of the results.
