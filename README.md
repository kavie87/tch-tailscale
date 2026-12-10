# Tailscale on Technicolor gateways

Installer for Tailscale on Technicolor / Telstra gateways running firmware **20.3.c** and newer (OpenWrt-based, TUN required).

Based on [UncleSam1966/tch-tailscale](https://github.com/UncleSam1966/tch-tailscale).

## Install on the modem

SSH in as root, then:

```sh
curl -skLo tailscale-setup https://raw.githubusercontent.com/kavie87/tch-tailscale/main/tailscale-setup
chmod +x tailscale-setup
```

### Default (LAN GUI only)

A new install:

- advertises this modem's LAN subnet, detected from the live routing table
- advertises an exit node
- accepts subnet routes advertised by other nodes (`--accept-routes=true`)
- leaves DNS on the modem's existing servers (`--accept-dns=false`)

Those servers are whatever the modem already uses: the ISP's, DHCP, or an address configured on the modem. The installer does not write DNS addresses into the modem configuration.

The web GUI stays on `http://192.168.0.1` and is **not** reachable at the Tailscale `100.x` address.

```sh
./tailscale-setup
```

Unattended:

```sh
./tailscale-setup -y
```

The first install also schedules a Tailscale upgrade for Saturday morning. `-c` turns that schedule off or on.

### Tailscale-managed DNS

`-D` is the only switch that turns Tailscale DNS on (`--accept-dns=true`). `-d` is still rollback, and is a different option.

Unattended, with remote GUI access and Tailscale DNS:

```sh
./tailscale-setup -ygD
```

On a modem that already has Tailscale, `-D` only changes the DNS preference. It does not reinstall Tailscale or log the node out:

```sh
./tailscale-setup -D
```

Turn Tailscale DNS back off and use the modem's servers again:

```sh
tailscale set --accept-dns=false
```

Turn it on without the installer:

```sh
tailscale set --accept-dns=true
```

The choice is stored in the Tailscale state file, so it survives a reboot and a binary upgrade (`-i` or `-d`). An upgrade does not change DNS or route preferences.

A modem that already has Tailscale also keeps its current route preference. On that modem, accept other nodes' routes with:

```sh
tailscale set --accept-routes=true
```

### GUI over Tailscale

Same install, plus the Technicolor Host-check patch so `http://100.x/` opens the GUI. Only devices on your tailnet can reach that address.

Fresh install:

```sh
./tailscale-setup -g
```

Unattended:

```sh
./tailscale-setup -yg
```

Already installed, GUI not enabled yet:

```sh
./tailscale-setup -g
```

Safe to run again.

## Other options

| Flag | What it does |
|------|----------------|
| `-a alias` | Tailscale machine name (default: gateway hostname) |
| `-c` | Toggle the weekly auto-update cron job |
| `-d` | Roll back one Tailscale version |
| `-D` | Enable Tailscale-managed DNS. Off on a new install unless this is set |
| `-i` | Upgrade Tailscale |
| `-r` | Remove Tailscale, keep node identity |
| `-u` | Remove Tailscale completely |
| `-U` | Replace this script from GitHub |
| `-y` | Answer yes to the confirm prompt |

`-y`, `-a`, `-g` and `-D` can be combined. Example: `./tailscale-setup -yg -a dja0231-main`.

After install, approve the device (and advertised subnet routes) in the [Tailscale admin console](https://login.tailscale.com/admin/machines). Routes advertised by other nodes are accepted automatically on a new install.

## Gateway web UI card

`./tailscale-setup` adds the Tailscale home-page card when [tch-gui-unhide](https://github.com/seud0nym/tch-gui-unhide) is already on the gateway. It downloads `tch-gui-unhide-xtra.tailscale` before Tailscale is allowed to change DNS, then runs `./tch-gui-unhide -y`. That reapplies the GUI unlock, which is what registers the card.

If that download fails, Tailscale is still installed. Run `./tailscale-setup -y` again to retry the card. That does not reinstall Tailscale or log the node out. If the system resolver cannot look up GitHub, the retry asks the modem's existing upstream DNS servers for that one download and does not change the modem's DNS settings.

The extra script is not run by itself. Without `tch-gui-unhide` on the gateway, the installer leaves the card out and says so.

The Tailscale information rows use the same measurements as the Mobile card on this firmware: 14px type, an 18px left margin (in line with the text after the status icon), and a 20px line height. The values stay bold. A long device alias wraps inside the card, clear of the background icon.

## Connectivity after a GUI update

Installing or refreshing the card runs `tch-gui-unhide`. On a DJA0231 with firmware 20.3.c.0501 that update dropped the modem's automatically allocated upstream DNS for about 38 seconds. DNS then recovered on its own, and Tailscale came back online without a restart.

After that GUI step, on a new install and on an existing `./tailscale-setup -y` or `./tailscale-setup -yg` run, the script checks the modem's system resolver. It looks up a name with `nslookup` and does not pass a DNS server. It retries every 5 seconds for up to 120 seconds. It does not edit `/etc/resolv.conf`, the generated upstream DNS files, or the Tailscale DNS preference, and it does not restart the mobile connection, DNSMasq, or Tailscale.

DNS and Tailscale have separate 120-second windows. On a later run DNS recovered at 45 seconds while Tailscale was still coming back; a single shared clock then expired before `Self.Online` was true. A manual check afterwards showed `BackendState` Running, `Self.Online` true, and an empty `Health` list.

When a lookup succeeds, the script reads `tailscale status --json` and waits up to its own 120 seconds for `Self.Online`. The modem's `jsonfilter` is asked for `@.Self.Online`, the same kind of path already used for `Self.DNSName`, `WantRunning`, and `RunSSH`. It prints a boolean as `true` or `false`. The check accepts that word with surrounding spaces or quotes, and it does not treat another node's `Online` as this node. The card-installed message only means the GUI update finished. If DNS or Tailscale is still down when its own wait ends, the script prints a warning and exits with an error so the run is not reported as fully operational. The node name, advertised routes, and other Tailscale settings are left as they were.

## Requirements

- Firmware 20.3.c or newer with `CONFIG_TUN=y` (`zcat /proc/config.gz | grep CONFIG_TUN`)
- Internet on the WAN
- Root SSH

Do **not** add a UCI `network.tailscale` interface or run `ifup tailscale`. That lets netifd take over `tailscale0` and strips the `100.x` address.
