# A non-setuid bwrap mode in crun

> This text is LLM generated.

- A build-time, basename-dispatched `bwrap` frontend is feasible, but is not just a CLI alias.
- libcrun supplies most kernel mechanisms; ordered filesystem construction and bwrap's FD/lifetime protocols need additional code.
- Prefer an in-memory OCI configuration plus narrowly scoped runtime extensions over a second namespace/mount engine.
- Current bubblewrap already rejects setuid execution; root-run ostree workflows still need an explicit compatibility decision.
- Source and caller research is complete; the native build was blocked, and no prototype or compatibility pass is claimed.

## Scope and source ledger

Research for [sandbox issue #81](https://github.com/bootc-dev/cgwalters-devspace-sandbox/issues/81)
and cgwalters-forge/tracker#2269, on 2026-12-22. All repository access was
read-only upstream; nothing was posted to `containers/*`. The proposal is an
optional crun build feature installing `/usr/bin/bwrap` as a hardlink to crun,
with no setuid or file-capability mode and only unprivileged user-namespace
setup. This document is the durable findings record; no implementation patch
is included. The prototype was optional and was not attempted after the build
prerequisite failure below.

Both required repositories were cloned during this run, not inferred from
installed versions. The consumer survey is representative source inspection,
not execution of those applications or a usage-frequency survey.

| Repository | Commit read | Local checkout outside the proposed change |
| --- | --- | --- |
| containers/bubblewrap | `10041dc38b56305317862a0f69d61f8f2113f774` (default branch; Meson version 0.13.2) | `/tmp/opencode/bwrap-research/bubblewrap` |
| containers/crun | `31936c6dc86878573854a7db7cb7a2403328d8d8` (`main`) | `/tmp/opencode/bwrap-research/crun` |
| containers/libocispec | `2bc7dbb12353ee7b052e47b35c70d5049ee6e60c` (crun submodule, initialized by autogen) | crun's `libocispec/` |
| flatpak/flatpak | `7f83d9ed987b3bc00aeff005cca4ff7df09f635a` | `/tmp/opencode/bwrap-consumers/flatpak` |
| coreos/rpm-ostree | `1c2f7d16ec9e2d2486a5f72f6b78368ba97924c3` | `/tmp/opencode/bwrap-consumers/rpm-ostree` |
| ostreedev/ostree | `e98c62b35897510969b6d0317e4526a45807c91f` | `/tmp/opencode/bwrap-consumers/ostree` |
| GNOME/glycin | `d70bad5dd51ca349b60b1a3eea14aebf6dd2f337` | `/tmp/opencode/bwrap-consumers/glycin` |
| GNOME/gnome-desktop | `6a16e56d21f43ef3b996c6c59745805f24612dbe` | `/tmp/opencode/bwrap-consumers/gnome-desktop` |
| containers/toolbox | `afae00677d58186d00801f6da209c90a1aeb0b84` | `/tmp/opencode/bwrap-consumers/toolbox` |
| openai/codex | `06f0c6eff1c3c9974f6012df2246c8189870dd16` | `/tmp/opencode/bwrap-consumers/codex` |
| anthropics/sandbox-runtime | `49abe53d05cc28c6de5cf9d556aa397598608ffd` | `/tmp/opencode/bwrap-consumers/sandbox-runtime` |

The initialized OCI runtime-spec submodule was
`f6cd17e3a5f563c2d29f6a0daef013ce5c4d9c46`; image-spec was
`4feed4a6674e59d301b9294f187ac46acb2de99f`. Links below pin the inspected
versions. The sandbox-runtime checkout was available by final review;
its version-probe behavior was inspected, not its complete option surface.

## 1. CLI surface and actual callers

The source's [usage and parser][B-cli], not an old distribution manpage, are
the compatibility target. The [XML manual][B-man] explains ordering and FD
contracts, but is not perfectly synchronized: `--bind-fd`/`--ro-bind-fd` are
in the source help/parser and current Flatpak, but absent from that manual.
The help calls `--seccomp` non-repeatable; the parser/manual implement
last-wins with a warning. Do not derive a parser solely from help text.

These are the complete public-help option families found in that source; arguments and
mapping details follow in section 2. There is no bwrap `--unshare-mount`:
the mount namespace and empty tmpfs root are implicit.

| Family | Options |
| --- | --- |
| Parsing and command | `--help`, `--version`, `--args`, `--argv0`, `--level-prefix`, `--` |
| Namespaces and identity | `--unshare-all`, `--unshare-user`, `--unshare-user-try`, `--unshare-ipc`, `--unshare-pid`, `--unshare-net`, `--unshare-uts`, `--unshare-cgroup`, `--unshare-cgroup-try`, `--share-net`, `--userns`, `--userns2`, `--pidns`, `--disable-userns`, `--assert-userns-disabled`, `--uid`, `--gid`, `--hostname` |
| Process environment | `--chdir`, `--umask`, `--clearenv`, `--setenv`, `--unsetenv`, `--new-session`, `--as-pid-1`, `--cap-add`, `--cap-drop` |
| Filesystem | `--bind`, `--bind-try`, `--ro-bind`, `--ro-bind-try`, `--dev-bind`, `--dev-bind-try`, `--bind-fd`, `--ro-bind-fd`, `--remount-ro`, `--proc`, `--dev`, `--tmpfs`, `--mqueue`, `--dir`, `--file`, `--bind-data`, `--ro-bind-data`, `--symlink`, `--chmod`, `--perms`, `--size`, `--overlay-src`, `--overlay`, `--tmp-overlay`, `--ro-overlay` |
| Security and supervision | `--seccomp`, `--add-seccomp-fd`, `--exec-label`, `--file-label`, `--lock-file`, `--sync-fd`, `--block-fd`, `--userns-block-fd`, `--info-fd`, `--json-status-fd`, `--die-with-parent`, `--not-a-security-boundary` |

Filesystem actions are an ordered program, not a set of mount destinations.
Most scalar options are last-wins; capability edits and filesystem actions
accumulate in order. `--perms`/`--size` modify the next eligible operation,
not every following operation. Parsing stops at the command or `--`, so
arguments belonging to the child must not be interpreted by crun's argp.
The parser additionally has private `--debug-opt=...` switches used by its
own tests; these are implementation-specific, not a public compatibility
promise (see section 6).

### Consumer evidence

| Consumer and pinned call site | Observed dependencies and significance |
| --- | --- |
| [Flatpak base setup][F-base], [namespace reuse][F-ns] | Explicit user/PID isolation where appropriate, IPC/network flags elsewhere in the builder, `--die-with-parent`, `--dev`, `--proc`, directory permissions, environment and symlinks. Flatpak also uses `--disable-userns` or `--assert-userns-disabled`, and `--userns`/`--userns2`/`--pidns` for namespace reuse. These cannot be postponed while claiming Flatpak compatibility. |
| [Flatpak data/status FDs][F-data], [seccomp][F-seccomp], [runtime/app mounts][F-mounts], [argument/lifetime helpers][F-fds] | `--file`, `--ro-bind-data`, `--perms`, `--info-fd`, compiled-BPF `--seccomp`, `--bind-fd`/`--ro-bind-fd`, `--lock-file`, `--args`, `--sync-fd`. Flatpak's argument helper also has a separate `--args=FD` path for xdg-dbus-proxy; that is not evidence that bwrap accepts equals syntax. FD ownership and locks are part of correctness, not optional debugging features. |
| [rpm-ostree `Bubblewrap::new`][R-bwrap] | `--dev /dev`, `--proc /proc`, `--dir /run`, `--dir /tmp`, `--chdir /`, `--die-with-parent`, PID/UTS/IPC and best-effort cgroup namespaces; network isolation except in nspawn. Read-only `/sys` and selected paths, root capability drops, operation-dependent writable `/usr`/`/etc` binds. This is often a root-run build/scriptlet environment, not a Flatpak-like rootless application. |
| [ostree `_ostree_sysroot_run_in_deployment`][O-bwrap], [zipl caller][O-zipl] | Similar common base with `/usr/bin/bwrap`, new `/dev` and `/proc`, directories, cwd, lifetime binding and PID/UTS/IPC/cgroup-try isolation. Deployment-specific binds; zipl adds writable `/boot`. A replacement must preserve writable-bind behavior, not make everything read-only. |
| [GNOME thumbnailer][G-thumb] | Read-only `/usr` and optional configuration/library paths, `--proc`, `--dev`, `--chdir /`, `--unshare-all`, `--die-with-parent`, output directory bound to `/tmp`, read-only input file. Also passes compiled-BPF `--seccomp` when [seccomp is enabled][G-thumb-seccomp]. The [launcher avoids this bwrap path inside Flatpak/Snap][G-thumb-launch]. A mount-only demonstration does not qualify this consumer. |
| [Glycin sandbox builder][G-glycin] | `--unshare-all`, `--die-with-parent`, cwd, read-only `/usr`, `--ro-bind-try` for linker/Nix paths, tmpfs home/runtime, `--clearenv` plus selected `--setenv`, symlinks, selected additional binds, and a compiled-BPF `--seccomp` FD. `--dbus-fd` earlier in this file belongs to the loader command, not bwrap. |
| [Codex Linux sandbox][A-codex] and [launcher][A-codex-launcher] | `--new-session`, `--die-with-parent`, user/IPC namespaces, optional PID/network namespaces, `--chdir`, `--cap-drop ALL`, policy-derived filesystem actions, then `--` and child command. The launcher adds `--as-pid-1` when using a new PID namespace and [probes help][A-codex-probe] for that option, `--argv0`, `--perms` and FD binds. The fully unrestricted case returns the original command instead. Help output is observable API here. |
| [Anthropic sandbox-runtime version probe][A-anthropic-version] | Runs `--version` and extracts the first numeric version token. A crun version printed first would be mistaken for the bwrap compatibility version. This probe controls a warning, not the mount plan; this is limited probe evidence, not a full second agent option survey. |
| [Toolbox create][T-create] | Calls Podman, not bwrap. A checkout-wide search found no `bwrap`/`bubblewrap` callsite. Toolbox is not a demonstrated bwrap consumer; sharing crun with Toolbox's OCI path is a packaging opportunity, not a compatibility test. |

Prioritize common binds/dev/proc/tmpfs and ordinary process setup for a
demonstrator, but Flatpak needs nearly the full FD and nested-namespace
surface. A small working thumbnailer-style invocation would not establish
Flatpak, ostree, or agent compatibility.
Flatpak may select a bundled `flatpak-bwrap`; qualification must explicitly
select the candidate with [the `FLATPAK_BWRAP` override][F-select] instead of
assuming `/usr/bin/bwrap` is used.

## 2. Mapping onto libcrun

The relevant sources are [container/context APIs][C-api], [container launch
and security sequencing][C-entry], [run/state lifecycle][C-run],
[Linux namespace and mount implementation][C-linux], and [seccomp][C-seccomp].
"Existing" below means a mechanism is present, not that invoking it through
the current public API reproduces bwrap semantics. Many low-level helpers
take internal container state and are not standalone supported APIs.

| bwrap behavior/options | Existing crun mechanism | Adapter or runtime work required |
| --- | --- | --- |
| Implicit mount namespace, invisible empty tmpfs root | OCI `linux.namespaces` mount entry, rootfs/pivot and mount machinery | Build the root privately and ephemerally; OCI normally consumes an existing rootfs directory. `root.path="/"` is rejected. Do not construct sandbox destinations in the host filesystem before isolation. |
| `--unshare-user`, `--unshare-user-try`, `--uid`, `--gid` | User namespace, `linux.uidMappings`/`gidMappings`, `process.user`; `libcrun_set_usernamespace` | Default bwrap IDs are the caller's numeric IDs, not container root. Use explicit one-ID maps and reproduce setgroups handling, but one mapping stage is insufficient for ordinary `--dev`: map the caller to namespace UID/GID 0 for devpts setup, then use a second userns mapping to the requested IDs. A no-privileged-helper mode is needed: current `write_id_map` attempts newuidmap/newgidmap for non-root callers even with explicit maps. |
| `--unshare-ipc`, `--unshare-pid`, `--unshare-net`, `--unshare-uts`, `--unshare-cgroup`, `--hostname` | Namespace array and hostname; crun supports these namespace kinds and already brings up loopback in a new network namespace | Match bwrap defaults (share unless requested, except mount/user requirement). A cgroup namespace does not mean cgroup resource management: disable cgroup management separately. Verify equivalent loopback behavior; do not invoke a container network manager. |
| `--unshare-all`, `--share-net`, `--unshare-cgroup-try` | Compose/omit namespace entries | Expand exactly to bwrap's supported namespaces, not crun's additional namespace kinds. Preserve override ordering. Best-effort probing/failure semantics differ from unconditional OCI namespace creation. |
| `--userns FD`, `--pidns FD` | Namespace `path` can name `/proc/self/fd/N`; crun has setns/join handling | Preserve FD identity/lifetime through launch. Joining a PID namespace and then creating a child PID namespace requires sequencing, not two duplicate OCI namespace entries. Permission/ownership requirements remain the kernel's. |
| `--userns2`, `--disable-userns`, `--assert-userns-disabled` | Basic userns/setns/sysctl mechanisms exist | Missing bwrap protocol: second userns switch after mounts, or namespaced max-user-namespaces limit plus nested userns and assertion. A single OCI namespace array/sysctl field does not express these stages. Do not silently replace the assertion with a seccomp policy or skip it. |
| `--bind`, `--ro-bind`, `--dev-bind` and `*-try` | OCI mounts with bind/rbind, ro/rw, nodev/nosuid flags; secure target resolution and recursive mount handling | Match recursive read-only behavior and inherited submount flags. Ordinary binds must not expose devices; dev-bind intentionally allows them. Skip missing sources only for try variants; other errors remain fatal. Preserve action order, including later writable submounts. |
| `--bind-fd`, `--ro-bind-fd` | FD-backed sources and crun's `config_fds` retention until mounts finish | Not equivalent to merely resolving an FD to a pathname early. Preserve source-object semantics and bwrap's validation; test across the userns boundary. Keep configuration FDs separate from child-inherited FDs. |
| `--remount-ro` | Remount and read-only flags | This operation is explicitly non-recursive. Do not translate to recursive ro-bind or reorder it past later mounts. |
| `--tmpfs`, `--size`, `--perms` | OCI tmpfs mount with size/mode options | Implement one-shot modifiers and parent creation permissions; defaults differ by operation. Empty root tmpfs must also disappear on sandbox teardown. |
| `--proc`, `--mqueue` | Filesystem mounts and PID/IPC namespaces | bwrap binds host `/proc` when sharing the PID namespace; it mounts fresh procfs when joining/creating a PID namespace. It conditionally makes writable proc sys/irq/bus/sysrq-trigger paths read-only in either case. Reproduce these protections, flags and arbitrary target paths; do not add unrelated OCI-template mounts/masks. mqueue uses its filesystem mount with the selected IPC namespace. |
| `--dev` | crun's device setup, tmpfs, devpts, rootless bind-device support | bwrap actually builds a tmpfs with selected host-device binds, links, shm directory and a new devpts; it does not mount a host devtmpfs. Match contents, permissions, ptmx and optional console behavior at arbitrary DEST, not only `/dev`. |
| `--dir`, `--symlink`, `--chmod`, `--file FD DEST` | Internal safe filesystem helpers; OCI rootfs can contain prepared files | Missing general ordered operation list interleaved with mounts. `--file` copies FD data into the constructed filesystem (default mode 0666); symlink is idempotent only for an identical target. Host-side staging cannot emulate actions after a bind onto the destination. |
| `--bind-data`, `--ro-bind-data` | FD-backed mount sources; temporary files/memfds could supply data | Copy input to an owned file, default 0600, apply one-shot permissions, then bind with appropriate flags. Retain through mount setup and close at the right phase. Not interchangeable with `--file`. |
| `--overlay-src`, `--overlay`, `--tmp-overlay`, `--ro-overlay` | Generic overlay filesystem mount options | Accumulate sources in bwrap order (reverse kernel lowerdir order); preserve source validation and private upper/work dirs for tmp-overlay. Kernel/rootless-overlay support must be checked rather than assumed from bind support. |
| `--seccomp FD` | Internal `libcrun_apply_seccomp` loads compiled BPF; `run.oci.seccomp_bpf_data` accepts base64 BPF through the normal launch path | Existing raw-BPF path avoids decompiling BPF into OCI syscall rules. Read/validate FD data and retain equivalent load timing, no-new-privileges, errors and ownership. Require support or reject filter requests: the current loader is a success-returning stub without HAVE_SECCOMP. The annotation path uses state-backed `seccomp.bpf`; it is not a zero-copy external-FD API. |
| `--add-seccomp-fd` | Same filter loader | Current launch path applies one generated/copied filter. Add ordered stacking with bwrap's mutual exclusion against `--seccomp`. bwrap applies filters both in its internal init before waiting and in the payload just before exec; retain both paths, not payload-only filtering. |
| `--cap-add`, `--cap-drop` | OCI process capabilities; libcap-based security setup | Start from bwrap's defaults, process edits in order, and handle ALL against available/permitted caps. Preserve bounding/permitted/effective/ambient behavior and always set no-new-privileges. Do not use crun's sample-spec capability defaults. |
| `--exec-label`, `--file-label` | `process.selinuxLabel`, Linux mount label and SELinux helpers | Exec label maps naturally; audit whether every bwrap-created temporary object receives the required file label. Reject requested unsupported labeling rather than ignoring it. |
| `--chdir`, `--umask`, environment edits | `process.cwd`, `process.user.umask`, `process.env`, args/executable setup | Explicit cwd maps, but default is old cwd if accessible, else HOME if accessible, else `/`, selected inside the final filesystem; PWD is updated. Snapshot caller environment and umask, apply edits in order (`--clearenv` still ends with PWD). crun's default umask 0022 is not bwrap's inherited default. |
| Command, `--argv0`, `--args FD`, help/version/diagnostics | OCI process args; JSON-C already available | Separate executable lookup from overridden argv[0]. Add bwrap parser and diagnostics; do not pass options to OCI argp. Parse NUL-delimited `--args` inline at its position, close consumed FD, prohibit nested `--args`, preserve empty arguments and the 9000-argument limit. No shell parsing. |
| `--new-session` | crun calls setsid in normal container entrypoint | bwrap does this only when requested. Need a compatibility switch to retain the caller's session/TTY when absent; `terminal=false` alone does not suppress crun's setsid. |
| `--die-with-parent` | crun uses PDEATHSIG in some helper processes, monitors/signals foreground containers | No equivalent end-to-end public option was found. Match bwrap's caller → monitor → init/command death chain, including parent-death races and reapplication after forks/credential changes. A helper's PDEATHSIG is not this contract. |
| Default init/reaper, `--as-pid-1` | crun foreground wait/subreaper; OCI payload is normally namespace PID 1 | bwrap normally inserts its own PID 1 when a PID namespace is requested, reports the initial application's status and reaps descendants. `--as-pid-1` suppresses that process. Supply an internal init/lifetime helper, not a required extra executable in the sandbox. |
| `--lock-file`, `--sync-fd` | Wait/monitor machinery and FD preservation | Need bwrap's lock ownership and sandbox-lifetime FD holder, not just initial-command lifetime. Its init retains sync FDs, normally closes them in the command, and lives through descendant cleanup. Preserve the special as-pid-1 semantics too. |
| `--info-fd`, `--json-status-fd` | PID/state reporting and wait status exist | Emit bwrap JSON: child-pid in the caller's PID namespace plus available namespace IDs; info is one report, JSON status additionally reports shell-encoded exit-code. Handle setup/exec failure, write timing and closure exactly. OCI pid-file/status are not compatible substitutes. |
| `--block-fd`, `--userns-block-fd` | Internal runtime synchronization sockets | New public/compatibility synchronization stages: block before command launch, or allow caller to populate ID maps before userns setup continues. The latter requires `--unshare-user` and `--info-fd`. Do not confuse these with sync-fd (lifetime only). |
| `--not-a-security-boundary` | Normal mount failures are errors | New explicitly opt-in warning/fail-open behavior for the limited failures bwrap permits. Keep ordinary mode fail-closed; reject unsupported behavior rather than quietly relaxing isolation. |

The namespace, UID/GID, cwd, init and FD distinctions above come directly from
[bwrap's main setup][B-main] and [final setup/exec][B-exec]. In particular,
`--unshare-user-try` cannot rescue an ordinary unprivileged user on a host
where user namespaces are disabled: bwrap already needs one implicitly.

## 3. Architecture recommendation and missing pieces

Use a small frontend with three distinct representations: parsed bwrap
options; an ordered filesystem/FD/lifecycle plan; and an in-memory OCI spec
for everything OCI can express. Keep the plan interpreter, JSON-C generation
and any libocispec access on the **library side**: the pinned [build boundary][C-boundary]
intentionally makes crun a pure consumer of exported libcrun APIs, without
direct JSON-C/libocispec headers or linkage. Add a narrow exported entrypoint
for basename dispatch to call, rather than violating that boundary.
Internally, generate JSON and use `libcrun_container_load_from_memory`, then
run through libcrun. Directly filling libocispec structs inside the library
is an alternative, but still requires container bookkeeping initialization.
JSON loading is the less coupled first implementation; it adds allocations,
not a subprocess or an OCI bundle on disk.

That is still **calling libcrun directly**. The alternative worth rejecting
is cherry-picking internal namespace/mount/security helpers to implement a
second launch engine. They depend on private state, sequencing and cleanup;
duplicating those paths loses much of the point of integration. Standard
OCI hooks launching host commands are also a poor replacement for an
in-process ordered filesystem interpreter.

An in-memory spec alone does **not** make the run stateless:
[`libcrun_container_run`][C-run] creates/checks state directories and copies
the configuration even when loaded from memory; the normal seccomp path
also stores BPF there. Initially use a private, mode-0700 per-run directory
on an appropriate runtime filesystem, with normal and failure cleanup. Avoid
persisting argument/environment data unnecessarily. A supported ephemeral
run API would ultimately fit bwrap better than hiding OCI container state
behind arbitrary IDs. No cgroup delegation, systemd user session, OCI bundle,
subuid allocation or container-image rootfs should be required.

The largest additions are (1) mount-interleaved filesystem operations and an
ephemeral root, (2) nested/reused userns stages and helper-free mapping,
(3) bwrap init and FD protocol ownership, and (4) compatibility controls for
session, executable/argv0, umask and cwd behavior. Extend libcrun at explicit
stages; do not encode every bwrap-specific operation as an undocumented
annotation. Keep the normal OCI behavior unchanged when the feature is off
and when invoked as crun.

### Dispatch and installation

The insertion point is [crun `main`, before `argp_parse`][C-main]. Existing
basename dispatch recognizes `krun` and `crun-*` handlers but still parses
OCI arguments. A proposed `--enable-bwrap` configure option (not present
today) should compile/link the frontend conditionally and branch only on
the exact basename `bwrap`. Preserve required common initialization,
including the dynload-libcrun path, before using library symbols. Guard
missing/empty argv defensively, and leave `crun-bwrap` behavior unchanged.

Install with a hardlink on the same filesystem under DESTDIR-aware packaging;
do not chmod the shared inode setuid or attach file capabilities. Test
installed hardlink identity, executable modes, uninstall and upgrades.
Distributions need an explicit package conflict/provider or alternatives
decision: silently overwriting an existing bubblewrap binary is not safe.
`--version` must disclose the implementation and targeted bwrap compatibility
level without pretending it is an upstream release; account for callers
that parse the first numeric token. Help must advertise only implemented
features, because callers use it for feature detection.

## 4. What changes without setuid

This is less of a divergence from *current* bubblewrap than the original
question suggests. [Bubblewrap 0.12.0 release notes][B-news] remove setuid
build support; the inspected source explicitly rejects differing real and
effective UIDs and unexpected file capabilities. Compare against that
non-setuid implementation, not historical privileged behavior.

For ordinary callers, a usable user namespace is mandatory (created or
supplied via `--userns`). Kernel policy, LSM restrictions or an enclosing
container may prevent it; report failure, never fall back to a weaker
sandbox. Unprivileged mappings normally map only the caller's UID/GID;
`--uid 0` means namespace root backed by that same caller, not host root.
Device access, source-path DAC and filesystem-mount restrictions remain
those of the caller and kernel. Rootless `/dev` construction uses host
device binds, not privileged host-device creation. Subordinate-ID helpers
are neither necessary nor acceptable as an implicit privileged fallback
under the proposed strict no-setuid scope.

Do not conflate "not installed setuid" with "never invoked by real root."
Current bwrap supports real-root workflows and can omit a user namespace
there. Its [privilege initialization][B-privs] also defaults to inheriting
root's effective capabilities, unlike an ordinary caller's empty requested
capability set. rpm-ostree and ostree call sites rely on privileged deployment/build
operations and writable binds. If this mode *always* requires unprivileged
userns semantics or refuses real UID 0, it is deliberately not a drop-in
replacement for those paths. Decide whether real-root invocations are out
of scope or supported in a constrained, explicitly tested userns mode;
do not claim full compatibility from a rootless-only test matrix.

## 5. Build, binary size and dependencies

### Measurements actually obtained

Host: RHEL 10.3, x86_64, kernel `6.12.0-264.14.1.el10_3.x86_64`, UID/GID
1001. `unshare -Ur true` succeeded (exit 0); this establishes only basic
userns availability, not that crun or bwrap's entire mount setup works.

| Check | Observed result |
| --- | --- |
| Native crun `./autogen.sh` at the pinned commit | Initialized submodules, then failed: `autoreconf: not found` (exit 127; timed repeat 0.07 s). No source build produced. |
| Toolchain/prerequisite inspection | No cc/gcc/clang, make, autoreconf or Meson found; pkg-config could not find json-c, libcap or libseccomp development metadata. `sudo -n true` required a password. |
| Podman Debian build-environment preflight | `podman run --rm --network=host -v /etc/egress-proxy/ca-bundle.pem:/etc/ssl/certs/ca-certificates.crt:ro docker.io/library/debian:bookworm-slim true` exited 125 during newuidmap namespace setup (`Could not open proc directory for target`). No container build ran. |
| Installed crun, **not** the source checkout | RPM `crun-1.31-1.el10_3.x86_64`, version 1.31, commit `a84965e1278d08d6c75d5b8a41a3e72a7a11fa5b`; `/usr/bin/crun` is 678,704 bytes. |
| Installed binary `size` | text 642,243; data 16,928; bss 1,080; total 660,251 bytes. This is section accounting, not installed file size. |
| Installed binary `readelf -d` NEEDED | libsystemd.so.0, libseccomp.so.2, libcap.so.2, libm.so.6, libjson-c.so.5, libgcc_s.so.1, libc.so.6. Feature output also reports SELinux/AppArmor/CRIU; NEEDED is not the complete list of optional dynamically loaded functionality. |
| Installed bubblewrap | No `bwrap` command was present. No bwrap binary-size or runtime comparison obtained. |

These data do **not** measure the incremental bwrap feature cost. There is
no before/after build, test-suite result or startup-performance result.

### Expected impact and how to measure it

[crun configure][C-config] already uses JSON-C, libcap and optional seccomp,
systemd, CRIU, handlers and other functionality. [Bubblewrap's Meson
build][B-build] links libcap and optionally SELinux; it does not require
GLib or libseccomp merely to load supplied BPF. A frontend using existing
libcrun facilities should not need a new mandatory third-party runtime
dependency, but capabilities, requested labels and seccomp must remain
available or fail clearly. A full crun dependency closure can be larger
than standalone bwrap's even when the frontend adds no new library.

The hardlink uses one executable inode, not a second binary's contents.
It does not eliminate the extra frontend/init code or shared-library
dependencies; package compression, hardlink preservation and mapped pages
are separate measurements. Avoid a speculative numeric delta.

On a provisioned builder, initialize the recorded submodules and run
`./autogen.sh`, then two out-of-tree builds with identical compiler,
optimization/LTO, library choices and stripping: baseline and proposed
`--enable-bwrap`. The latter option does not exist yet. Measure file bytes
(`stat`), sections (`size`), direct dependencies (`readelf -d`), complete
runtime dependency closure and package installed size. Also build once with
the option disabled to verify no dispatch/link/dependency regression.
Measure both crun and libcrun.so in shared/dynload builds: most of the new
code may reside in the library rather than the executable.
Compare against a freshly built non-setuid bwrap at the pinned commit,
and benchmark repeated `/bin/true` launches plus peak RSS on the same host.
Report dynamic and static configurations separately; do not compare a
stripped distro executable with an unstripped developer build.

## 6. Running bubblewrap's tests against a future build

This is a reproducible **plan**, not a report of executed compatibility
tests. Provision compiler/build dependencies from the upstream READMEs,
Meson/Ninja, Python, Bash, libcap (including `getpcaps`), util-linux
(`findmnt`), libseccomp Python bindings (the `seccomp` module), and optional
SELinux development dependencies. Provision `tap.runner` for per-test
seccomp TAP reporting, or also record unittest's stderr totals. Run as an ordinary
user on a disposable test VM with permitted user namespaces and the needed
filesystems. Repeat on SELinux-enforcing and AppArmor systems and on
representative minimum/current kernels. Do not make the executable setuid.

Set `BW_SRC` to the pinned bubblewrap checkout, `BW_BUILD` to an absolute
out-of-tree build directory, and `CRUN_STAGE` to a future staged install
containing the *actual ELF* `bin/crun` (verify with `file`, not a libtool
shell wrapper). Use absolute, whitespace-free paths: the shell suite expands
`$BWRAP` unquoted. Make the matching libcrun library resolvable for
shared/dynload builds, using the staged library path or proper install RPATH.
Build the upstream helper programs as well as bwrap:

```sh
meson setup "$BW_BUILD" "$BW_SRC" -Dtests=true -Dman=disabled
meson compile -C "$BW_BUILD"
meson test -C "$BW_BUILD" --print-errorlogs
```

First record that baseline's TAP results. For the replacement, create an
unprivileged **hardlink named bwrap**, and export the paths:

```sh
mkdir -p "$CRUN_STAGE/compat-bin"
ln "$CRUN_STAGE/bin/crun" "$CRUN_STAGE/compat-bin/bwrap"
export BWRAP="$CRUN_STAGE/compat-bin/bwrap"
export G_TEST_SRCDIR="$BW_SRC" G_TEST_BUILDDIR="$BW_BUILD"
export BWRAP_MUST_WORK=1
"$BWRAP" --ro-bind / / --proc /proc --dev /dev --unshare-user -- /bin/true
"$BWRAP" --dev-bind / / --tmpfs /tmp true
"$BWRAP" --ro-bind / / true
```

Stop if any preflight fails; the latter two mirror the shell/Python suite
availability probes, including **implicit** userns setup. An explicit
`--unshare-user` smoke test alone may pass while those probes fail.
Do not mistake skips for compatibility.
[tests/meson.build][B-tests] explicitly sets BWRAP to its own executable,
so merely setting `BWRAP=... meson test` does **not** redirect the suite.
Invoke the five registered integration scripts directly (or deliberately
change that Meson test environment in a disposable checkout):

```sh
timeout 180 bash "$BW_SRC/tests/test-run.sh"
timeout 180 python3 "$BW_SRC/tests/test-sandbox.py"
timeout 180 python3 "$BW_SRC/tests/test-seccomp.py"
timeout 180 bash "$BW_SRC/tests/test-specifying-pidns.sh"
timeout 180 bash "$BW_SRC/tests/test-specifying-userns.sh"
```

Capture stdout/stderr and exit status independently for each command, parse
TAP, and compare actual pass/fail/skip counts with baseline. The Python
tests can skip unavailable bwrap/seccomp support even with exit 0;
`BWRAP_MUST_WORK` only bypasses the shell library's availability skip.
Without `tap.runner`, test-seccomp.py collapses all unittest results into
one TAP item, so TAP item counts alone are not adequate. Some shell tests
assert exact help/error strings; classify those formatting mismatches
separately, but do not count them as passes.
`test-utils` validates upstream utility code, not crun compatibility.
There is also an implementation-specific wrinkle: the Python helper probes
`--debug-opt=print-assumed-kernel`, and two sandbox tests force bwrap's
openat/mount-setattr fallback implementations with private debug options.
Record those separately from public-CLI compatibility failures. A future
test-porting patch should identify and adapt only implementation-specific
cases, not weaken public behavior assertions or fabricate a passing result.
Keep timeouts: namespace-reuse scripts wait on their launched sandbox and
can otherwise hang when setup fails. Clean up remaining test processes in
the disposable VM after a timeout. Do not run a partial prototype as the
system `/usr/bin/bwrap`.

After suite parity, add differential cases for FD closure/inheritance,
argument-file limits, nested namespace protocols, init/descendant lifetime,
signals/exit statuses, default TTY/session/cwd/environment/umask, labels,
and mount action ordering. Then exercise the cited real callers, including
Flatpak namespace reuse/instance locking, thumbnail generation, image
decoding, root-run ostree operations if supported, and agent subprocess
cancellation. Keep negative capability/isolation checks fail-closed. None
of these application tests was executed in this run.

## 7. Acceptability, risks and phased plan

Acceptability is an engineering assessment, **not maintainer agreement**.
crun's [stated goal of being usable as a library][C-readme] supports reuse;
its existing argv[0] handlers establish a dispatch precedent, but not an
agreement to maintain a second CLI/security contract. Current bwrap's
LGPL-2.1-or-later code and libcrun's LGPL-2.1-or-later library are broadly
compatible starting points; preserve notices and review individual copied
files and executable linkage before proposing a code import. No upstream
issue or PR was filed as part of this work.

The strongest argument is shared maintenance of mount/userns/security
mechanisms and less duplicate installed code where both tools already
exist. The strongest objections are a large compatibility promise, changed
failure behavior at a security boundary, persistent OCI state overhead,
and coupling a minimal sandbox tool to crun's larger release/dependency
surface. Root-run consumers, bwrap version probing, distro LSM policy and
package ownership are adoption gates, not polish. An unsupported option
must be rejected before execution; never ignore it or retry less isolated.

1. **Agree on scope and API first.** Choose the bwrap compatibility version,
   real-root policy and strict prohibition on privileged mapping helpers.
   Discuss only through an authorized future upstream process; this run
   makes no upstream contact. Establish the reference tests and size budget.
2. **Experimental opt-in frontend.** Exact basename dispatch, build/install
   guards, parser, environment/identity and simple read-only binds, tmpfs,
   proc/dev and cwd. Add ordered filesystem support in the isolated setup
   stage. Unknown options fail closed. Ship under a test-only path, not as
   a distribution replacement; validate normal crun behavior feature-off/on.
3. **Process and FD parity.** Implement reaper/as-pid-1, death chain, sessions,
   locks, sync/info/status/block FDs, args/data FDs and raw/stacked seccomp.
   Add nested/reused namespaces, labels, modifiers and overlay behavior.
   Re-run all five integration scripts, recording skips explicitly.
4. **Consumer qualification.** Start with GNOME-style sandboxes, then agent
   cancellation/FD tests, full Flatpak protocols, and supported ostree/root
   operations. Measure same-toolchain binary/dependency/startup/RSS deltas.
5. **Packaging only after parity.** Security/compatibility review, upgrade
   and package conflict policy, optional hardlink installation and ongoing
   differential CI against the pinned/updated upstream suite. A narrower
   frontend can remain useful, but must not be advertised as drop-in bwrap.

The decision is therefore **feasible, substantial compatibility project**,
not "add an argv[0] check and translate a few flags." Reusing an in-memory
OCI configuration wins for the shared core; bwrap-specific sequencing and
lifetime semantics still require explicit libcrun work.

[B-cli]: https://github.com/containers/bubblewrap/blob/10041dc38b56305317862a0f69d61f8f2113f774/bubblewrap.c#L289-L366
[B-man]: https://github.com/containers/bubblewrap/blob/10041dc38b56305317862a0f69d61f8f2113f774/bwrap.xml
[B-main]: https://github.com/containers/bubblewrap/blob/10041dc38b56305317862a0f69d61f8f2113f774/bubblewrap.c#L2900-L3308
[B-privs]: https://github.com/containers/bubblewrap/blob/10041dc38b56305317862a0f69d61f8f2113f774/bubblewrap.c#L794-L831
[B-exec]: https://github.com/containers/bubblewrap/blob/10041dc38b56305317862a0f69d61f8f2113f774/bubblewrap.c#L3397-L3589
[B-news]: https://github.com/containers/bubblewrap/blob/10041dc38b56305317862a0f69d61f8f2113f774/NEWS.md#L75-L105
[B-build]: https://github.com/containers/bubblewrap/blob/10041dc38b56305317862a0f69d61f8f2113f774/meson.build#L68-L138
[B-tests]: https://github.com/containers/bubblewrap/blob/10041dc38b56305317862a0f69d61f8f2113f774/tests/meson.build
[C-api]: https://github.com/containers/crun/blob/31936c6dc86878573854a7db7cb7a2403328d8d8/src/libcrun/container.h#L284-L327
[C-entry]: https://github.com/containers/crun/blob/31936c6dc86878573854a7db7cb7a2403328d8d8/src/libcrun/container.c#L1400-L1590
[C-run]: https://github.com/containers/crun/blob/31936c6dc86878573854a7db7cb7a2403328d8d8/src/libcrun/container.c#L3506-L3664
[C-linux]: https://github.com/containers/crun/blob/31936c6dc86878573854a7db7cb7a2403328d8d8/src/libcrun/linux.c
[C-seccomp]: https://github.com/containers/crun/blob/31936c6dc86878573854a7db7cb7a2403328d8d8/src/libcrun/seccomp.c
[C-main]: https://github.com/containers/crun/blob/31936c6dc86878573854a7db7cb7a2403328d8d8/src/crun.c#L452-L511
[C-config]: https://github.com/containers/crun/blob/31936c6dc86878573854a7db7cb7a2403328d8d8/configure.ac
[C-readme]: https://github.com/containers/crun/blob/31936c6dc86878573854a7db7cb7a2403328d8d8/README.md#L32-L42
[C-boundary]: https://github.com/containers/crun/blob/31936c6dc86878573854a7db7cb7a2403328d8d8/Makefile.am#L153-L178
[F-base]: https://github.com/flatpak/flatpak/blob/7f83d9ed987b3bc00aeff005cca4ff7df09f635a/common/flatpak-run.c#L2359-L2464
[F-ns]: https://github.com/flatpak/flatpak/blob/7f83d9ed987b3bc00aeff005cca4ff7df09f635a/common/flatpak-run.c#L3880-L3906
[F-data]: https://github.com/flatpak/flatpak/blob/7f83d9ed987b3bc00aeff005cca4ff7df09f635a/common/flatpak-run.c#L1695-L1730
[F-seccomp]: https://github.com/flatpak/flatpak/blob/7f83d9ed987b3bc00aeff005cca4ff7df09f635a/common/flatpak-run.c#L2260-L2284
[F-mounts]: https://github.com/flatpak/flatpak/blob/7f83d9ed987b3bc00aeff005cca4ff7df09f635a/common/flatpak-run.c#L3590-L3698
[F-fds]: https://github.com/flatpak/flatpak/blob/7f83d9ed987b3bc00aeff005cca4ff7df09f635a/common/flatpak-bwrap.c#L373-L588
[F-select]: https://github.com/flatpak/flatpak/blob/7f83d9ed987b3bc00aeff005cca4ff7df09f635a/common/flatpak-utils.c#L651-L658
[R-bwrap]: https://github.com/coreos/rpm-ostree/blob/1c2f7d16ec9e2d2486a5f72f6b78368ba97924c3/rust/src/bwrap.rs#L200-L304
[O-bwrap]: https://github.com/ostreedev/ostree/blob/e98c62b35897510969b6d0317e4526a45807c91f/src/libostree/ostree-sysroot-deploy.c#L3313-L3391
[O-zipl]: https://github.com/ostreedev/ostree/blob/e98c62b35897510969b6d0317e4526a45807c91f/src/libostree/ostree-bootloader-zipl.c#L495-L500
[G-thumb]: https://github.com/GNOME/gnome-desktop/blob/6a16e56d21f43ef3b996c6c59745805f24612dbe/libgnome-desktop/gnome-desktop-thumbnail-script.c#L675-L779
[G-thumb-launch]: https://github.com/GNOME/gnome-desktop/blob/6a16e56d21f43ef3b996c6c59745805f24612dbe/libgnome-desktop/gnome-desktop-thumbnail-script.c#L1057-L1073
[G-thumb-seccomp]: https://github.com/GNOME/gnome-desktop/blob/6a16e56d21f43ef3b996c6c59745805f24612dbe/libgnome-desktop/gnome-desktop-thumbnail-script.c#L880-L897
[G-glycin]: https://github.com/GNOME/glycin/blob/d70bad5dd51ca349b60b1a3eea14aebf6dd2f337/glycin-core/src/sandbox.rs#L270-L470
[A-codex]: https://github.com/openai/codex/blob/06f0c6eff1c3c9974f6012df2246c8189870dd16/codex-rs/linux-sandbox/src/bwrap.rs#L272-L364
[A-codex-launcher]: https://github.com/openai/codex/blob/06f0c6eff1c3c9974f6012df2246c8189870dd16/codex-rs/linux-sandbox/src/launcher.rs#L43-L56
[A-codex-probe]: https://github.com/openai/codex/blob/06f0c6eff1c3c9974f6012df2246c8189870dd16/codex-rs/linux-sandbox/src/launcher.rs#L205-L225
[A-anthropic-version]: https://github.com/anthropics/sandbox-runtime/blob/49abe53d05cc28c6de5cf9d556aa397598608ffd/src/sandbox/linux-sandbox-utils.ts#L1365-L1379
[T-create]: https://github.com/containers/toolbox/blob/afae00677d58186d00801f6da209c90a1aeb0b84/src/cmd/create.go#L484-L496
