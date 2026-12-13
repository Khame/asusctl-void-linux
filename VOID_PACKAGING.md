# Void Linux packaging: asusctl maintainer notes

This repository holds the install docs and release notes. The packaging source
is not here. The single copy is `srcpkgs/asusctl/` in
[Khame/void-packages](https://github.com/Khame/void-packages).

Users should read [README.md](README.md) instead.

## Where the files live

| Path (in `Khame/void-packages`) | What it is |
|---|---|
| `srcpkgs/asusctl/template` | the `xbps-src` template: version, checksum, dependencies, `do_install` |
| `srcpkgs/asusctl/files/asusd/run` | runit `run` script for `asusd` |
| `srcpkgs/asusctl/files/asusd-log/run` | `svlogd` logger for `/var/log/asusd` |
| `srcpkgs/asusctl/files/xdg-autostart/asusd-user.desktop` | starts `asusd-user` with the session |
| `srcpkgs/asusctl/files/plasmoid/` | the Plasma widget |
| `srcpkgs/asusctl-plasma` | symlink to the template for the optional Plasma subpackage |
| `srcpkgs/asusctl/REMOVE` | stops package processes before removal |
| `srcpkgs/asusctl/REMOVE.msg` | explains the remaining administrator service link |
| `docs/` | signed packages, `x86_64-repodata`, the public key and the landing page |

## About the template

The template defines `do_build()` as `cargo build --release --locked` and
`do_check()` as `cargo test --workspace --locked`. It does not use
`build_style=gnu-makefile`: the upstream default target only runs that cargo
command, and its version probe uses `grep -P`, which Void's grep does not
support. Both functions export `GETTEXT_SYSTEM=1`. `gettext-sys` then uses the
gettext built into glibc instead of compiling a bundled copy.

Upstream `make install` is not used. It installs systemd units. `do_install`
places every file by hand.

The version is a git snapshot: `version=6.5.0.20261210` and
`_commit=e2417f365584edbb8f63b88ed6e609785da7f544`. `distfiles` uses
`${_commit}` and there is no `wrksrc`; `xbps-src` renames the extracted
directory by itself.

`data/asusd.rules` is not installed. It only sets `TAG+="systemd"` and
`ENV{SYSTEMD_WANTS}+="asusd.service asus-shutdown.service"`, both of which
eudev ignores. runit starts `asusd`.

`REMOVE` stops the asusd service, its logger and the session processes before
the package files are removed. It does not remove `/var/service/asusd`, because
that link is created and owned by the administrator. `REMOVE.msg` explains how
to remove the link manually.

`asus-shutdown` is not installed either. It waits for a `PrepareForShutdown`
signal from logind and then calls `systemctl`. Void's `/usr/bin/shutdown` never
sends that signal. The helper would never run.

runit takes the place of systemd: `/etc/sv/asusd` and `/etc/sv/asusd/log` come
from `files/`. The logger creates `/var/log/asusd` itself, because empty
directories do not survive package creation. The `supervise` symlinks are made
by `runsv` at runtime and are not shipped.

The Plasma widget is in the optional `asusctl-plasma` subpackage. Its runtime
dependencies are declared by that subpackage rather than hidden in a message.

Build dependencies are `pkg-config rust cargo clang cmake gettext git`,
`eudev-libudev-devel dbus-devel pcre2-devel libxkbcommon-devel libzstd-devel`
and `gtk+3-devel`. Check dependencies are `clang21-devel` and `SDL2-devel`:
the bindgen-backed Cargo tests need libclang and the workspace simulator tests
link against SDL2. Runtime dependencies are `dbus` and `eudev`.

## Building locally

```sh
git clone --depth=1 https://github.com/void-linux/void-packages.git
cd void-packages
./xbps-src binary-bootstrap

git clone --depth=1 https://github.com/Khame/void-packages.git /tmp/khame-void-packages
cp -a /tmp/khame-void-packages/srcpkgs/asusctl srcpkgs/

./xbps-src pkg asusctl
./xbps-src check asusctl
sudo xbps-install --repository=hostdir/binpkgs asusctl
```

The package ends up in `hostdir/binpkgs/`. To try the service:

```sh
sudo ln -sfn /etc/sv/asusd /var/service/asusd
sudo sv status asusd
sudo sv down asusd
```

Build pitfalls:

- Empty directories do not survive `.xbps` creation. `vmkdir var/log/asusd`
  does nothing, and the directory has to be created in the run script.
- Building the same `version` and `revision` again needs
  `./xbps-src -f pkg asusctl`. Without `-f` the old package is reused.

There is no CI on these repositories. Releases are built by hand.

## Author and license

Khame ([@Khame](https://github.com/Khame)),
[khame.dev@protonmail.com](mailto:khame.dev@protonmail.com)

MIT for the material written here. Upstream asusctl is MPL-2.0.
