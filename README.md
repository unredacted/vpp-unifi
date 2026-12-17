# vpp-unifi

Upstream [VPP](https://fd.io/) built and packaged for Ubiquiti UniFi
gateways, with a fix of our own only as a labelled, temporary hotfix.

## Why this exists

UniFi OS 4.x is Debian 11 (bullseye) on arm64 with glibc 2.31 — a
combination nobody publishes VPP packages for, at any version:

- fd.io publishes bullseye packages **amd64 only**; its arm64 builds
  are **Ubuntu only** (jammy/noble).
- Debian has never packaged VPP.
- Substituting the jammy arm64 deb fails outright: its symbol floor is
  GLIBC_2.34 against UniFi OS's 2.31, and bullseye's dpkg can't even
  unpack its zstd members.

Someone has to link VPP against the fleet's libc. This repo is where.

**This is repackaging, not forking.** Every build clones upstream
`FDio/vpp` at a pinned release tag or stable-branch commit, asserts the
working tree is clean, and only passes build-config make variables (such
as platform selection). The published manifest records the exact
upstream commit.

The one exception is a **hotfix patch set**: a fix we need on our
gateways before upstream has it, applied on top of the pinned commit,
labelled in the release tag (`-hf<id>`), listed patch by patch in the
manifest and release notes, and carried only until it is upstreamed
(see [Hotfix patches](#hotfix-patches)). A build without one is upstream
verbatim.

## Supported gateways

| Gateway | SoC | Platform | Pin | Status |
|---|---|---|---|---|
| EFG on UniFi OS 5.x (Debian 11) | Marvell CN9670 (CN96xx D0) | `octeon9` | [`pins/efg-bullseye.toml`](pins/efg-bullseye.toml) → `vpp-v26.10-b4caea981-octeon9-bullseye-arm64` | CI build verified; not yet run on an EFG. Last hardware-validated: `vpp-v26.06-8a556fbe1-octeon9-bullseye-arm64` (full-table FIB sync + readback verify on a reference EFG) |
| EFG on UniFi OS 6.x (Debian 13) | Marvell CN9670 (CN96xx D0) | `octeon9` | [`pins/efg-trixie.toml`](pins/efg-trixie.toml) → `vpp-v26.10-b4caea981-octeon9-trixie-arm64` | ran under PacketFrame on a lab EFG on 6.0.17 (2026-11-19: install over v26.06, attach with PacketFrame 0.6.3's v26.06 bindings, FIB readback verify over 179,700 routes, keep-VPP adoption, full teardown and cold start). No packets forwarded through VPP yet: the lab's member ports had no carrier. 0.6.3's sampler plugin (built for 26.06) is refused by this VPP, so flow export's VPP path needs a PacketFrame built from packetframe#403 or later (see [Installing](#installing-on-a-gateway)) |

Pick the row for the firmware the gateway runs (`cat /etc/debian_version`).
The bullseye build cannot install on UniFi OS 6.x: it depends on
`libssl1.1`, which Debian 13 does not ship. Pins that serve one gateway
build the same VPP source (enforced by `.github/workflows/pins.yml`), so
one consumer build drives either.

Other UniFi gateways are candidates as need arises — add a pin file,
and the workflow does the rest. The EFG pin's comments carry the full
empirical record of why `platform = "octeon9"` is mandatory there
(short version: DPDK's cnxk PMD hard-fails on the CN96xx D0 stepping
and both DPDK PMD families require NPA mempool ops VPP doesn't
provide, so VPP's **native octeon driver** — built only under
`VPP_PLATFORM=octeon9` — is the only mainline path onto that NIC).

## Releases

Each build publishes under a tag of the form:

```
vpp-<vpp ref>-<platform>-<distro>-<arch>-b<N>
vpp-<vpp ref>-<commit:9>-<platform>-<distro>-<arch>-b<N>        # a commit on the release's stable branch
vpp-<vpp ref>-<commit:9>-hf<id>-<platform>-<distro>-<arch>-b<N> # that commit plus a hotfix patch set
```

e.g. `vpp-v26.10-b4caea981-octeon9-trixie-arm64-b27` (v26.10 plus the
fixes on `stable/2610` up to b4caea981, build 27).

`N` is the build workflow's run number, which VPP's own version script
appends to the package version as `~b<N>`: build 27 of that source is
`26.10.0-16~gb4caea981~b27-octeon9`, in every package, in `show
version` and in what VPP plugins are built against. A rebuild of the
same source (after a packaging fix, say) is a new release with a new
version; a published release's assets are never replaced. dpkg orders
numbered builds by `N`.

Releases published before build numbers (2026-11-28 and earlier) have
no `-b<N>` and no `~b<N>`, e.g. `vpp-v26.06-octeon9-bullseye-arm64` (the
v26.06 tag) and `vpp-v26.06-8a556fbe1-octeon9-bullseye-arm64` (v26.06
plus the fixes on `stable/2606` up to 8a556fbe1). `vpp-v26.10-*` was
rebuilt under its tag on 2026-11-28 without a version change. A `~`
sorts before the end of a version, so dpkg ranks the first numbered
build of a source below that source's unnumbered release: `dpkg -i`
installs it anyway, warning that it is downgrading, while `apt-get
install` of the package by name would keep the unnumbered one. FD.io has tagged no point release since
v22.10.1; a release's fixes land on its `stable/YYMM` branch, so a pin
names that branch and the exact commit on it (see `pins/efg-bullseye.toml`). Tags are deliberately
gateway-agnostic: two gateways sharing a platform share one artifact.

Release assets:

- `vpp_*.deb` etc. — the packages, flat-named so `sha256sum -c
  SHA256SUMS` works after downloading into one directory
- `vpp-api-json.tar.gz` — the `.api.json` API-definition bundle, for
  binary-API codegen (consumed by
  [unredacted/packetframe](https://github.com/unredacted/packetframe)'s
  `vpp-offload` module); published separately so codegen never
  downloads ~100 MB of .debs
- `manifest.json` — exact upstream commit, platform, driver inventory,
  the release tag, build number and package version, and the workflow
  run that produced it
- `SHA256SUMS`

A release only appears after CI has verified the packages in a clean
container of the target distro: glibc symbol floor within the pin's
`glibc_floor`, no unresolved shared libraries, the Octeon driver
present in the installed tree, and no maintainer script in any package
that touches PCI driver bindings or stops a running VPP (install trap
5). Publication ordering guarantees this — the publish job runs after
verification, never alongside it.

Historical note: builds up to 2026-08 were published on
unredacted/packetframe (tags `vpp-v26.06-octeon9-bullseye-arm64`,
`vpp-v22.02-generic-bullseye-arm64` — the AF↔VF mailbox-proof
artifact — and `vpp-v26.06-generic-bullseye-arm64`). Those releases
remain there for link stability; everything new publishes here.

## Hotfix patches

A pin may name a hotfix patch set, `patches = "<set>"`: a directory
`patches/<set>/` of `git format-patch` files. `build.yml` applies them in
name order on top of the pinned commit with `git am` (fixed committer,
author dates, so the same set gives the same commits and package
version on every build), and the release tag gains `-hf<id>`, the first
8 hex of the sha256 of the set's files in that order. A changed patch is
a new tag and so a new build. The manifest lists each patch (file,
sha256, subject), the set and the patched head; the release notes and
title say it is a hotfix build.

A patch is carried here only when all of these hold:

- it fixes a problem seen on our gateways, and the fix is for upstream:
  written against upstream's code, in upstream's style, with a commit
  message upstream could take as it is;
- it is tested on a lab gateway before any production gateway installs
  the hotfix build (a hotfix release is published like any other, and
  installing it is the consumer's choice, as always);
- it is sent upstream once a gateway has run it, and dropped from the
  set when the pin moves to a commit that carries it. A set is named for
  the source it applies to (`v26.10-69027bb09`), so a bump of `commit`
  means a new set: every patch is looked at again, and one upstream now
  has is not ported.

`.github/workflows/pins.yml` checks on every PR that each pin's set
applies to the commit it pins, and that the pins for one gateway name
the same set.

Current set (`v26.10-69027bb09`, both EFG pins):

| Patch | Fixes | Upstream |
|---|---|---|
| `0001-octeon-bound-tx-by-the-SQB-flow-control-count-and-co.patch` | The octeon driver's non-TM send path bounded a send queue only by its own count, which chained packets drive below zero; a burst then overfilled the queue past its SQBs and the NIX disabled it (`NIX_SQINT_SQB_ALLOC_FAIL`, `LMT_ERR` errcode 6). One port goes dark, or every buffer drains into the dead queue and nothing forwards. | Not yet sent; unchanged on master as of 2026-12-16 |

## Installing on a gateway

Download the build for the gateway's Debian release (see
[Supported gateways](#supported-gateways)):

These are the newest builds that have run on an EFG. The bullseye
v26.10 build has not (the lab gateway runs UniFi OS 6.x), so UniFi OS
5.x stays on v26.06 until it has.

A consumer's VPP plugins are built for one VPP version, and VPP refuses
any other at load (VPP itself still starts). The build number is part
of that version, so a plugin built for one build of a VPP source does
not load into another. PacketFrame's sampler
plugin, the VPP path of its flow export, is built for the release its
`SOURCE.json` names: on v26.10 it needs a PacketFrame built from
packetframe#403 or later, or flow export loses its VPP-path samples.

```sh
# Pick the line for the gateway's firmware:
tag=vpp-v26.10-b4caea981-octeon9-trixie-arm64    # UniFi OS 6.x (Debian 13)
tag=vpp-v26.06-8a556fbe1-octeon9-bullseye-arm64  # UniFi OS 5.x (Debian 11)

# Into a fresh directory named for the release: with an earlier download
# left in the same place, gh refuses to overwrite its SHA256SUMS, and
# `./*.deb` below would hand apt both versions' packages.
gh release download "$tag" -R unredacted/vpp-unifi -D "$tag"

# SHA256SUMS lists bare file names: check from inside the directory.
(cd "$tag" && sha256sum -c --ignore-missing SHA256SUMS)
```

GitHub stores a `~` in an asset name as `.`. Releases built past a tag
(package versions like `26.06.0-16~g8a556fbe1`) are named the way GitHub
stores them, so `SHA256SUMS` matches the downloaded files. The two
releases published before that rename (`vpp-v26.06-8a556fbe1-octeon9-*`,
2026-11-12) list `~` names; check them with
`(cd "$tag" && sed 's/~/./' SHA256SUMS | sha256sum -c --ignore-missing)`.
The bytes are the same; only the names differ.

Five traps, every one of which has cost real time on a router —
the third cost a factory reset, the fifth a forwarding outage:

```sh
# 1. Mask the service BEFORE install: the deb's postinst starts VPP.
#    (On a re-run, stop it first: systemctl stop vpp.service)
systemctl mask vpp.service

# 2. VPP_INSTALL_SKIP_SYSCTL=1 is MANDATORY. The deb writes
#    vm.nr_hugepages=1024 assuming 2 MB pages; on UniFi's 64K-page
#    kernel (512 MB default hugepages) that is a 512 GiB hugepage
#    request on a 64 GB box, applied at install time.
cd "$tag" && VPP_INSTALL_SKIP_SYSCTL=1 apt-get install -y ./*.deb

# 3. VERIFY no boot-time hugepage sysctl landed. The env var above
#    skips `sysctl --system` at INSTALL time only — upstream's deb
#    also SHIPS /etc/sysctl.d/80-vpp.conf, which systemd re-applies
#    on EVERY BOOT. Left in place it bricked a 64 GB EFG on
#    2026-08-21: the install verified clean, and the next reboot
#    reserved ~all RAM into 512 MB hugepages before userspace could
#    configure an interface; recovery required Recovery Mode + a
#    factory reset. Releases built here after 2026-08-21 remove the
#    file from the vpp .deb at packaging (the first of the repo's
#    three packaging deviations — recorded in manifest.json and the
#    release notes), so for them the rm is a no-op and the check is the
#    point. For any artifact downloaded earlier, this step is what
#    prevents the brick. Either way: not done until it prints clean.
rm -f /etc/sysctl.d/80-vpp.conf
ls /etc/sysctl.d/ | grep -i vpp && echo "STILL PRESENT — do not reboot" \
  || echo "clean"

# 4. /tmp is noexec on UniFi OS — stage anything executable under
#    /root, not /tmp.

# 5. Upgrading from a release published before 2026-11-28 (every
#    release so far): stop VPP's user (e.g. PacketFrame) FIRST, then
#    install, then start it again. Those packages' postrm unbinds
#    every device bound to vfio-pci, igb_uio or uio_pci_generic, and
#    dpkg runs the INSTALLED package's postrm on upgrade: with VPP
#    running, that pulled its VFs out from under it while the NIC's
#    flow-steering rules still sent traffic into them, a blackhole
#    until the supervisor tore down. Their preinst also stops any
#    running VPP. Releases built with this repo's postrm and preinst
#    removals do neither, so once one is installed, the next can be
#    installed while the old VPP keeps forwarding. See "Upgrading
#    while VPP runs" below.
```

### Upgrading while VPP runs

Upstream's `vpp` package does two things on install, upgrade and
removal that a VPP run by a consumer (PacketFrame's vpp-offload, not
`vpp.service`) does not survive:

- its `preinst` runs `start-stop-daemon --stop --exec /usr/bin/vpp`,
  which stops every running VPP, whoever started it. dpkg runs the
  NEW package's preinst, on every install and upgrade;
- its `postrm` unbinds every device bound to vfio-pci, igb_uio or
  uio_pci_generic and rescans PCI. dpkg runs the OLD (installed)
  package's postrm, on upgrade as well as on remove and purge.

Releases built here with the second and third packaging deviations
drop both; their preinst still creates the `vpp` group, and their
`manifest.json` `packaging` note names both removals. Every release
published before 2026-11-28 has neither. Device binding is the
consumer's job: PacketFrame binds the VFs at attach and returns them
at teardown.

What an install does to a running VPP depends on both ends. Check the
installed package with `test -e /var/lib/dpkg/info/vpp.postrm`: the
file exists for an unfixed one. Check the one being installed with
`dpkg-deb -I vpp_*.deb preinst | grep start-stop-daemon`: it prints
for an unfixed one.

| Installed now | Installing | Running VPP |
|---|---|---|
| any | unfixed (a rollback included) | stopped by the new package's preinst |
| unfixed | fixed | keeps running, but the old postrm unbinds its VFs: stop its user first |
| fixed | fixed | keeps running and forwarding |

The last row is the staged upgrade: install, then restart VPP through
its user when ready. Until then the running process stays the old
VPP. dpkg never writes into an installed file: it unpacks each one
beside the old as `<name>.dpkg-new` and `rename(2)`s it into place, so
the running process keeps its already-mapped binary, libraries and
plugins (the old inodes live on until it exits). VPP loads no code
from disk after startup. This was checked in v26.10's source (at the
pinned commit), covering every `dlopen()` in VPP's tree that runs
inside the vpp process:

- **Plugins** (`vpp-plugin-*`) load in `vlib_plugin_early_init()`,
  called once from `vlib_unix_main()` before the init functions
  (`src/vlib/unix/main.c`). It is the only caller of
  `vlib_load_new_plugins()`, and the only plugin CLI is `show plugins`
  (`src/vlib/unix/plugin.c`).
- **Device drivers** (`vpp-drivers`, the native octeon driver among
  them) load in `vnet_dev_load_drivers()`, called from the
  `vnet_dev_main_init` init function (`src/vnet/dev/dev.c`).
- **Crypto engines** (`vpp-crypto-engines`) load in
  `vnet_crypto_load_engines()`, called once from a
  `VLIB_MAIN_LOOP_ENTER_FUNCTION` (`src/vnet/crypto/crypto.c`).
- **The built-in API test plugins** load in `vat_builtin_main_init()`,
  called once when the API process starts
  (`src/vlibmemory/memclnt_api.c`, `src/vpp/api/plugin.c`).

The other `dlopen()` calls are in separate programs (`src/vat`,
`src/vat2`) and the VCL preload library (`src/vcl`). DPDK is linked
statically into `dpdk_plugin.so`.

Two consequences:

- From the install on, any start of VPP runs the new version. That
  includes a crash restart by the supervisor. A consumer's plugins
  and API bindings must match the new version before it is installed
  (see the sampler-plugin note above).
- `vppctl` from the new package talks to the old VPP until the
  restart. The CLI goes over a socket, so this works.

`vpp.service` is still stopped on remove (prerm) and restarted on
upgrade (postinst), as upstream does it. That reaches only a VPP the
unit started, and under a consumer the unit stays masked (trap 1).

Operational guidance for running VPP under PacketFrame's supervision
(steering, failover, health) lives in packetframe's
`docs/runbooks/vpp-offload.md`.

## Bumping a pin

Usually nothing here is by hand: every Monday
`.github/workflows/vpp-upstream.yml` opens a PR when a pinned stable
branch has moved, or when FD.io has tagged a newer release line, with
the changed `.api` files listed (the ones packetframe vendors called
out) and a build-and-verify run reported on it. Dependabot does the
same for the GitHub Actions. By hand, the steps are:

1. Edit the pin file (e.g. `pins/efg-bullseye.toml`). For a release's latest
   fixes, keep `ref` on the release tag and move `commit` to the new
   head of its `branch` (`stable/YYMM`), in full. For a new release,
   change `ref` (and `branch`/`commit`, or drop them to build the tag
   alone). Edit every pin for that gateway
   together (`pins/efg-bullseye.toml` and `pins/efg-trixie.toml` for the EFG):
   `pins.yml` fails a PR whose pins for one gateway disagree on `ref`,
   `commit` or `platform`.
2. PR to `main`. The merge triggers `.github/workflows/build.yml`,
   which builds on a free native arm64 runner inside a container of
   the target distro (~45 min), verifies, and publishes the new tag.
   **It publishes nothing PacketFrame does not work with:** before the
   publish job, and gating it, PacketFrame's sampler plugin is built
   against the new debs and passes its live-VPP smoke test,
   PacketFrame's binary-API bindings must regenerate unchanged from the
   new `.api` bundle, and its vpp-offload must still parse the new VPP's
   CLI output (FIB summaries, error counters, interface counters). A
   bump that fails any of them waits for a PacketFrame
   branch that fixes it; dispatch the build with `packetframe-ref` set
   to that branch (procedure: packetframe's
   `crates/modules/vpp-offload/vpp-api/README.md`, "The gate").
3. The workflow skips entirely if any build of the pin is already
   published (a release whose tag is the pin's, with or without
   `-b<N>`), so accidental triggers cost seconds. A published pin is
   never rebuilt because `build.yml` changed. `workflow_dispatch`
   offers `force` (build anyway: a new release under a new build
   number and package version, beside the published ones, which
   consumers move to when they re-pin) and `publish=false`
   (build-and-verify only). No run replaces a published release's
   assets: consumers pin them by sha256.
4. Consumers upgrade on their own schedule — that separation is the
   point: VPP artifacts change maybe twice a year, consumer releases
   monthly, and rollback must be independent in both directions. Old
   tags stay published forever so rollback is always a re-download.
5. Consumers that generate code against `vpp-api-json.tar.gz` bind to
   a release, not to this repo: packetframe vendors the bundle plus
   the release's `manifest.json` and byte-checks both against the tag
   in its own CI, and its CRC handshake refuses any running VPP whose
   wire format disagrees — so publishing a new tag here changes
   nothing for a deployed fleet until the consumer re-vendors and
   decides, from its codegen diff, whether the bump is paperwork or a
   breaking wire-format change. Procedure and compatibility model:
   packetframe's `crates/modules/vpp-offload/vpp-api/README.md`.

## License

The build scripts and configuration in this repo are
GPL-3.0-or-later (see [LICENSE](LICENSE)). The **published artifacts
are built from upstream VPP source**, licensed Apache-2.0 by the fd.io
project. A release without `-hf` in its tag is unmodified upstream
source; one with it carries the hotfix patches its manifest lists,
written for upstream and under upstream's license, and nothing else. There are exactly THREE packaging deviations, all removals
from the `vpp` .deb, each made after it took a router down:
`etc/sysctl.d/80-vpp.conf` is removed (it bricked a router; install
trap 3 above); the `postrm` is removed (it unbinds every user-mode PCI
device on upgrade, remove and purge, and blackholed a router's
traffic); and the `preinst`'s `start-stop-daemon --stop --exec
/usr/bin/vpp` line is removed (it stopped any running VPP on every
install and upgrade). See "Upgrading while VPP runs" above. All three
are recorded in each release's `manifest.json` and release notes. Beyond
those removals and a labelled hotfix on its way upstream, changing VPP
would be a fork, and this repo refuses to become one.
