# What utmctl can automate

Research for #209, part of map #205. Checked on 2026-11-28.

## Question

Can `utmctl` (or another tool) script a UTM macOS guest from start to
finish: restore a clean snapshot, run `sh mac` twice, and report whether
the second run changed anything? What are the limits of macOS guests on
Apple Silicon?

## Answer

**Yes, on this Mac, with UTM 5.0.9 or later.** UTM 5.0.9 added snapshots
for Apple Virtualization VMs on a macOS 27 host, and `utmctl snapshot`
commands to drive them. This Mac runs macOS 27.2.1 on arm64, so it
qualifies. The loop is:

1. `utmctl snapshot restore` the clean snapshot (VM stopped).
2. `utmctl start`, then wait for `utmctl ip-address` to return an address.
3. `ssh` into the guest and run `sh mac`, then run it again.
4. Compare the output and a before-and-after manifest of the second run.
5. `utmctl stop`.

The catch is step 3. `utmctl exec` and `utmctl file push/pull` need the
QEMU guest agent, and that only exists on the QEMU backend. macOS guests
use the Apple backend, so every command and file has to go in over SSH
(or a VirtioFS shared folder). The snapshot has to be taken with Remote
Login already on and the host's SSH key already trusted.

Two things checked locally: **UTM is not installed on this Mac** (no
`/Applications/UTM.app`, no `utmctl` on `PATH`), and neither is `tart`.

## What utmctl does

Source: `utmctl/UTMCtl.swift` and `Scripting/UTM.sdef` at tag
[`v5.0.9-2`][tag] of utmapp/UTM. `utmctl` is "a wrapper around the
AppleScript interface" and lives at
`/Applications/UTM.app/Contents/MacOS/utmctl` ([scripting docs][docs]).

| Subcommand | What it does | Works for a macOS guest? |
| --- | --- | --- |
| `list`, `status`, `version` | Inventory | Yes |
| `start [--disposable] [--recovery]` | Boot or resume | Yes. `--disposable` needs macOS 27 on the host |
| `start --provision-username … --provision-ssh` | Creates the account and turns on Remote Login on first boot | Yes, macOS 27 host **and** guest, first boot after install only |
| `stop`, `suspend`, `discard-state` | Power | Yes |
| `snapshot list/create/restore/overwrite/rename/delete/scan` | Snapshots | Yes on a macOS 27 host, VM **stopped** for create and restore |
| `clone`, `delete` | Copy or remove a VM | Yes |
| `ip-address` | Guest IP | Yes. Apple VMs are looked up by MAC address in the host's ARP table, not asked |
| `exec`, `file pull`, `file push` | Run a command, copy a file | **No.** QEMU guest agent only |
| `usb list/connect/disconnect` | USB passthrough | macOS 27 host |

The AppleScript dictionary adds `make` and `install`, which create a
macOS VM and install macOS from an IPSW (or the latest one the host
supports). So even building the clean VM can be scripted, which `utmctl`
alone cannot do.

### Evidence for the limits

- **Guest agent is QEMU only.** `withGuestAgent` in
  `Scripting/UTMScriptingVirtualMachineImpl.swift` throws
  `operationNotSupported` unless the VM is a `UTMQemuVirtualMachine`. The
  Guest Suite in the sdef says "QEMU guest agent must be running".
- **IP lookup for Apple VMs.** `queryIp` has a branch commented "Apple
  Virtualization backend: no guest agent available" that reads the first
  network's MAC address and calls `ipFromARP`. It only works while the VM
  is running, and only for the first network.
- **Snapshots need the VM stopped.** `UTMAppleSnapshotBackend` is
  `@available(macOS 27, *)` and its `supports` returns
  `!isRunning || operation == .delete`. The comment says
  "Virtualization cannot change the layers of a disk that is attached".
  Disk snapshots are ASIF layers. An Apple snapshot never holds the
  running state of a live machine, so a restore means a cold boot.
- **First-boot provisioning.** The sdef says it "Only applies to the first
  start after macOS is installed and is never saved. Requires the Apple
  backend, macOS 27 or later, and a guest with macOS 27 or later." It is
  built on `VZMacGuestProvisioningOptions` in
  `Services/UTMAppleVirtualMachine.swift`.
- **No utmctl over SSH on the host.** `UTMCtl.swift` prints "utmctl does
  not work from SSH sessions or before logging in." when Apple Events are
  refused. The loop must run in a logged-in GUI session on the host. This
  does not affect SSH *into* the guest.
- **Exit codes.** The 5.0.9 notes say commands "now exit with a failure
  status when they fail" (#7933), so a shell script can rely on `set -e`.
- **Screen and keyboard input** on the Apple backend works only through
  the VM's open display window (sdef, Input Automation Suite). It is a
  fallback, not something to build on.

Release notes for [v5.0.9][release] confirm: "Snapshots: … Works with
QEMU VMs on macOS and iOS 26, and with Apple Virtualization VMs on
macOS 27", "(macOS 27) AVF: Run without saving changes", "Scripting:
Snapshots are now scriptable objects, and utmctl gains `snapshot` and
`discard-state` commands" and "(macOS 27) Scripting: Set up the user
account, automatic login and Remote Login of a new macOS VM on first
boot (#7757)".

## Getting commands and files into a macOS guest

- **SSH.** The only general way. Turn on Remote Login when building the
  golden image, either with `--provision-ssh` on first boot or by hand,
  put the host's public key in `~/.ssh/authorized_keys`, then take the
  snapshot. Use `ssh -o StrictHostKeyChecking=accept-new` or pin the
  guest's host key, because the address comes from DHCP.
- **Shared folders (VirtioFS).** UTM's [macOS guest page][macos] says
  VirtioFS needs macOS 13 or later on host and guest, and the guest
  mounts it with `mount_virtiofs share <mount point>`. Good for handing
  over a checkout of this repo or collecting logs. It is configured on
  the VM (stopped), not per command.
- **`sudo` is the hard part.** `sh mac` calls `sudo chsh`, the Homebrew
  installer needs `sudo`, and some casks (`gpg-suite-no-mail` is a
  `.pkg`) ask for a password. Over a non-interactive SSH session there is
  no one to type it. Options: a `NOPASSWD` drop-in in `/etc/sudoers.d`
  baked into the golden image, or `ssh -t` and type it. The first makes
  the test less like a real fresh Mac, so say so in the slice.

## Telling that the second run changed nothing

`sh mac` cannot be compared byte for byte, because it always calls
`brew update`, `gem update parity`, `asdf plugin update`,
`brew upgrade asdf` and, through `laptop.local`, `brew upgrade`. Those
can pick up a new release between the two runs. Run them back to back
in one session to keep that window small, and treat an upgrade as noise,
not a failure. Three checks, cheapest first:

1. **Exit status.** `mac` traps `EXIT` and prints `failed` on a non-zero
   status. Both runs must exit 0.
2. **brew bundle output.** In Homebrew's `bundle/installer.rb`, an entry
   that needs nothing prints `Using <name>`. Anything else prints
   `<verb> <name>`, such as `Installing`. On the second run every bundle
   line should be `Using`. `grep -E '^(Installing|Upgrading) '` on the
   second log should find nothing.
3. **A state manifest.** Before and after the second run, capture
   `brew list --versions`, `brew list --cask --versions`, `brew tap`,
   `asdf current`, `gem list parity`, `dscl . -read ~ UserShell`,
   `/etc/shells`, and checksums of `~/.zshrc`, `~/.zshrc.local` and
   `~/.tool-versions`. `diff` the two. This catches `append_to_zshrc`
   writing a line twice, which brew's output never would.

A disk-level diff is possible on Apple VMs (take a snapshot between the
runs and compare), but it is noisy (caches, logs, Spotlight) and slow.
The manifest is the better test.

## macOS guest limits on Apple Silicon

- **Two macOS VMs at once.** Virtualization.framework has an error code,
  `VZError.Code.virtualMachineLimitExceeded`, "Unable to create an
  additional VM." ([Apple][vzlimit]). The figure of two comes from
  Apple's macOS licence, not checked this session. One test VM at a time
  is all this loop needs.
- **Host and guest versions.** macOS guests need an Apple Silicon host on
  macOS 12 or later. Snapshots, disposable mode and USB need a macOS 27
  host. Provisioning needs macOS 27 on both ([UTM macOS page][macos],
  sdef).
- **No live snapshot.** Apple snapshots hold disks only, so every run
  starts with a cold boot.
- **Not quite a fresh Mac.** A UTM guest has no Apple Account, no App
  Store sign-in and whatever the golden image's Setup Assistant answers
  were. `sh mac` installs nothing from the App Store today, so this does
  not matter yet. It would for `mas`.

## Alternative: tart

[cirruslabs/tart][tart] (latest 2.42.0, 2026-11-17) is a CLI-first tool
on the same Virtualization.framework, so it shares the limits above.

- `tart clone`, `tart run --no-graphics`, `tart ip`, `tart stop`,
  `tart delete`. There are no snapshots. A clean start is
  `tart clone golden run && … && tart delete run`. How cheap a clone
  is on disk was not checked.
- `tart exec` exists, but `Sources/tart/Commands/Exec.swift` says it
  "Requires Tart Guest Agent running in a guest VM" and that "all
  non-vanilla Cirrus Labs VM images already have the Tart Guest Agent
  installed."
- Ready-made images. The [image templates][images] say
  `macos-*-vanilla` has "no additional software preinstalled", while
  `macos-*-base` "comes with `brew`". Only vanilla is a fair test of
  `sh mac`, and vanilla has no guest agent, so it is SSH again
  (`admin`/`admin`, per the [quick start][tartqs]). `--dir` shares mount
  at `/Volumes/My Shared Files`.
- Licence: `LICENSE` is the Functional Source License 1.1 (ALv2 future
  licence). Personal use is a permitted purpose. Surprise: the copyright
  line reads "Copyright 2022-2026 OpenAI".

Tart would save building the golden image by hand, and runs over SSH on
the host once the keychain is unlocked ([FAQ][tartfaq]). UTM keeps the
VM Rob already uses, and its snapshots fit "restore a clean snapshot"
exactly. Neither tool gets past SSH for a vanilla macOS guest.

## Recommendation

Stay with UTM, now that it is 5.0.9 and the host is macOS 27. Install
UTM first, since it is not on this Mac. Build one golden VM by hand or
with `install` plus `--provision-ssh`, add an SSH key and a sudoers
drop-in, shut it down and `utmctl snapshot create … clean`. Then a
script of about thirty lines runs the loop above, from a logged-in
session on the host.

## Sources

- utmapp/UTM at [`v5.0.9-2`][tag]: `utmctl/UTMCtl.swift`,
  `Scripting/UTM.sdef`, `Scripting/UTMScriptingVirtualMachineImpl.swift`,
  `Services/UTMAppleSnapshotBackend.swift` (read on `main`, same feature
  set confirmed at the tag), `Services/UTMAppleVirtualMachine.swift`
- [UTM v5.0.9 release notes][release]
- [UTM scripting docs][docs], [UTM macOS guest page][macos]
- [Apple: `virtualMachineLimitExceeded`][vzlimit]
- cirruslabs/tart `LICENSE`, `Sources/tart/Commands/Exec.swift`,
  [quick start][tartqs], [FAQ][tartfaq]
- [cirruslabs/macos-image-templates README][images]
- Homebrew `Library/Homebrew/bundle/installer.rb` (Homebrew 7.0.17, local)
- `thoughtbot/laptop/mac` at `6723ed1`, and `laptop.local` in this repo

[tag]: https://github.com/utmapp/UTM/tree/v5.0.9-2
[release]: https://github.com/utmapp/UTM/releases/tag/v5.0.9
[docs]: https://docs.getutm.app/scripting/scripting/
[macos]: https://docs.getutm.app/guest-support/macos/
[vzlimit]: https://developer.apple.com/documentation/virtualization/vzerror/code/virtualmachinelimitexceeded
[tart]: https://github.com/cirruslabs/tart
[tartqs]: https://tart.run/quick-start/
[tartfaq]: https://tart.run/faq/
[images]: https://github.com/cirruslabs/macos-image-templates
