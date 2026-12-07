# Fedora RPM

The project builds RPMs for Fedora 44 and 45 (x86_64) and attaches the binary and source RPMs to tagged [GitHub releases](https://github.com/VITO-RMA/vpn-jumphost/releases). These are project RPMs, not packages in the Fedora repositories. Download the binary RPM matching your Fedora release (`.fc44.x86_64.rpm` or `.fc45.x86_64.rpm`), then install it:

```bash
sudo dnf install ./vpn-jumphost-[0-9]*.fc*.x86_64.rpm
```

DNF pulls in Fedora's `openconnect`, `ocproxy`, and `chromium` packages. Fedora's Chromium launcher is `/usr/bin/chromium-browser`, which jumphost detects automatically. Running the VPN does not require root or a TUN device.

## Set up your user service

As your normal desktop user, copy the example if you don't already have a config:

```bash
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/vpn-jumphost"
cp --update=none /usr/share/vpn-jumphost/config.example.toml \
  "${XDG_CONFIG_HOME:-$HOME/.config}/vpn-jumphost/config.toml"
```

Edit `vpn_url` and `[domains]` for your VPN, and set `serve_pac = true` if you want the local PAC server. Then authenticate and start the service:

```bash
jumphost authenticate
systemctl --user daemon-reload
systemctl --user enable --now vpn-jumphost.service
jumphost doctor
jumphost test-tunnel
jumphost logs -f
```

Keyring storage requires a Secret Service provider in your desktop session (for example, GNOME Keyring). If you don't have one, see the credential-file alternatives in the [README](../README.md#running). Installing the RPM does not enable the service or touch your personal config. After an upgrade, use `systemctl --user restart vpn-jumphost.service` if it was already running. Before uninstalling, run `systemctl --user disable --now vpn-jumphost.service`.

## Known issues and workarounds

### Fedora `ocproxy` package fails to route traffic (`tcp_connect() returned -4`)

On Fedora 45 (and potentially Fedora 44), Fedora's packaged `ocproxy` (`ocproxy-1.60-17.20190728gitc98f06d`) is built against lwIP 2.x without calling `netif_set_link_up(&netif)`. Because lwIP 2.x requires both `NETIF_FLAG_UP` and `NETIF_FLAG_LINK_UP` in `ip4_route()`, `ocproxy` never emits any packets over `VPNFD`:

- `jumphost doctor` may show `[ok]` for `ocproxy (VPN)` on `127.0.0.1:1080`,
- `jumphost test-tunnel` passes direct probes but times out on VPN-side probes (`upstream SOCKS5 CONNECT failed with REP=0x04`),
- `jumphost logs` shows `warning: start_connection: tcp_connect() returned -4` (`ERR_RTE`) when connecting to raw IPs through `:1080`.

**Workaround (until Fedora fixes its `ocproxy` RPM):** build upstream `cernekee/ocproxy` (which bundles lwIP 1.4.1) and place it ahead of `/usr/bin/ocproxy` in `PATH`:

```bash
sudo dnf install -y gcc make git libevent-devel autoconf automake
git clone --depth 1 https://github.com/cernekee/ocproxy.git /tmp/ocproxy
cd /tmp/ocproxy
./autogen.sh
./configure
make -j"$(nproc)"
```

Then install the resulting `ocproxy` binary using either option:

- **System-wide** (picked up automatically by `vpn-jumphost.service`, whose default `PATH` starts with `/usr/local/bin`):
  ```bash
  sudo install -Dm 0755 /tmp/ocproxy/ocproxy /usr/local/bin/ocproxy
  systemctl --user restart vpn-jumphost.service
  ```
- **User-local** (no `sudo` for installation; uses a systemd user drop-in):
  ```bash
  install -Dm 0755 /tmp/ocproxy/ocproxy "$HOME/.local/bin/ocproxy"
  mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user/vpn-jumphost.service.d"
  printf '[Service]\nEnvironment="PATH=%%h/.local/bin:/usr/local/bin:/usr/bin"\n' \
    > "${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user/vpn-jumphost.service.d/ocproxy.conf"
  systemctl --user daemon-reload
  systemctl --user restart vpn-jumphost.service
  ```

Verify end-to-end routing with `jumphost test-tunnel` (all probes should pass). Once Fedora ships a fixed `ocproxy` package, remove the local binary (and the drop-in if used), run `systemctl --user daemon-reload`, and restart `vpn-jumphost.service`.

### `Failed to set vring #0 RX backend` in `openconnect` logs

On Fedora 45, `/dev/vhost-net` is world-accessible (`0666`), so `openconnect` 9.21 attempts vhost-net setup even with `--script-tun` and logs:

```text
Failed to set vring #0 RX backend: Socket operation on non-socket
```

This is benign: `openconnect` falls back cleanly and tunnel traffic is unaffected.

## Build from a checkout

On Fedora 44 or 45, run from the repository root:

```bash
sudo dnf install cargo-rpm-macros cmake dbus-devel gcc make pkgconf-pkg-config \
  rpm-build systemd-rpm-macros tar gzip
bash contrib/fedora/build-rpm.sh
```

The build helper takes the version from `Cargo.toml`, vendors the locked dependencies (this step needs crates.io access, or a populated Cargo cache), and invokes `rpmbuild` without root. `rpmbuild` compiles and runs the Rust tests offline using Fedora's Cargo macros. The binary RPM, source RPM, and any debug RPMs are written to `contrib/fedora/.pkg-cache/` by default; pass an output directory as the first argument to override it.
