# ntab
a somewhat small POSIX shell network interface "manager"

this was primarily written for my distro [Basix Linux](https://basixlinux.org/), but is pretty agnostic as to where it runs.

this is a very closely related project to [stab](https://github.com/kkrruumm/stab), instead of having a complex parser or a daemon, every interface file gets one small file, in one spot, configured pretty much the same way stab is.

this is *pretty* small, but there's a lot here. as of the time of writing, this `cloc`s in at 306 sloc.

# dependencies

* any POSIX-capable shell
* `ip` either from iproute2 or busybox (busybox needs `CONFIG_FEATURE_IP_RULE` if you want to use `wg_table`)
* some set of coreutils plus `sed`, `grep`, and `od`
* `dhcpcd` or `udhcpc` if you intend on using dhcp, dhcpcd is preferred if both are available
* `wpa_supplicant` and `wpa_passphrase if you intend on using wifi
* `wg` from wireguard-tools if you intend on using wireguard
* sometimes `nft` (read below)

# usage

by default, stab looks for interface files in `/etc/net.d`.

in general, these files are just POSIX shell scripts that are sourced/executed to set variables or define functions.

given these files are run as root and may contain things like your wifi passphrase or wireguard keys, ntab refuses to run files that aren't owned by root and `chmod 600`'d, or at least not r/w for users other than root. this also applies to `/etc/net.d` and every directory above it, if anyone other than root can write to any of them, ntab will refuse to do anything at all.

an example of this directory structure may be something like:

```
/etc/net.d
├── 10-lo
├── 20-eth0
├── 30-wlan0
└── 40-wg0
```

where they are run in the order they come in (note the 10/20/30 at the start of each file)

the interface name defaults to the filename minus its number, so `20-eth0` configures `eth0`. only letters, numbers, `-`, and `_` are allowed in names, so any potential package manager leftovers such as from `bpm` are ignored.

```
ntab up        # bring up every file in order, skipping noauto ones
ntab up eth0   # only bring up 20-eth0
ntab down wg0  # bring down only wg0
ntab down      # bring down everything ntab brought up, in reverse order as startup
```

ntab keeps state for everything it brought up in `/run/ntab/<iface>`. `down` will only ever trust that state, not the file, so editing or deleting a file while its interface is up won't break it.

only one file is allowed to own an interface name at a time, bringing up a second file for the same interface (for example, `wlan0` at home and a `wlan0` at work) will take the first one down first.

# options

every option is optional, anything unset by a file is empty, values are never inherited from the environment.

* `iface` - interface name, this defaults to the filename minus its ordering number
* `noauto` - set this to skip this file on a plain `ntab up`, it only comes up when directly requested
* `create` - create the link first, this value is passed to `ip link add .. type`, e.g. `bridge`, `wireguard`, or `vlan id 10`; anything ntab creates here is deleted again on `down`.
* `parent` - parent link for `create`, e.g. `eth0` for a vlan
* `mac` - mac address
* `mtu` - mtu
* `master` - bridge or bond for this interface
* `link_opts` - anything else passed to `ip link set`
* `down` - set to configure the link but not bring it up
* `addr` - addresses, one per line, e.g. `192.168.1.10/24`; v4 and v6 addresses may be mixed
* `gateway` - default gateways, one per line, v4 or v6
* `routes` - extra routes, one per line, passed to `ip route add`; a route that names its own `table` keeps it.
* `dhcp` - set to get a lease via dhcpcd or udhcpc
* `slaac` - set to accept router advertisements (ipv6 autoconfig)
* `wifi` - networks, one `ssid passphrase` per line; earlier lines win when several are in range, leave the passphrase unset for an open network
* `wg_conf` - a `wg_setconf` style config file, must be owned by root and `chmod 600`'d like usual
* `wg_key` - wireguard private key
* `wg_port` - listen port
* `wg_peer` - peer public key
* `wg_endpoint` - peer endpoint, `host:port`
* `wg_allowed` - peer allowed IPs
* `wg_keepalive` - persistent keepalive interval
* `wg_psk` - peer preshared key
* `wg_table` - full tunnel routing through a routing table, a table number or `auto` to pick a free one (read below)

keys and passphrases here are passed around on stdin as opposed to the the command line so they don't leak through argv.

# hooks

a file may also define any or all of these functions which will run when it sounds like they will be:

* `pre_up` - if this fails, the interface isn't brought up
* `post_up`
* `pre_down`
* `post_down`

given these files are just POSIX shell scripts, get wild with it

# examples

loopback:
```
addr=127.0.0.1/8
```

dhcp with slaac:
```
dhcp=1
slaac=1
```

static addressing, note the newlines:
```
addr='192.168.1.10/24
fd00::10/64'
gateway='192.168.1.1
fd00::1'
```

wifi, try home first, then a phone hotspot, and then an open network:
```
wifi='home hunter2 hunter2
phone thisisapassphrase
cafe'
dhcp=1
```

a vlan:
```
iface=eth0.10
create='vlan id 10'
parent=eth0
addr=10.0.10.2/24
```

a bridge with eth0 as its child, as two files:
```
# 10-br0
create=bridge
dhcp=1
```
```
# 20-eth0
master=br0
```

a wireguard full tunnel:
```
create=wireguard
wg_key=...
wg_peer=...
wg_endpoint=somevpnprovider.org:51820
wg_allowed='0.0.0.0/0, ::/0'
wg_keepalive=25
wg_table=auto
addr=10.8.0.2/32
gateway=10.8.0.1
```

a wireless network profile that only comes up when specifically requested and sets dns on the way up:
```
iface=wlan0
noauto=1
wifi='hotsignals crazygoodpassphrase'
dhcp=1

post_up() {
    printf '%s\n' 'nameserver 10.0.1.1' > /etc/resolv.conf
}
```

again, since these are just POSIX shell scripts, this can really be "abused" for gain.

i can imagine using a hook to trigger some sort of action such as an rsync to a server when connecting to a specific network, or behavior of that category in general.

# notes

this should work fine with both busybox `ip` and iproute2.

with a strict `rp_filter` (`net.ipv4.conf.all.rp_filter=1`) the kernel will drop the handshake replies with a full tunnel; if `nft` is installed, ntab will add a few mangle rules (ntab-<iface> tables) to fix this, if it isn't, ntab will just warn you- figure it out or set `rp_filter` to `2` instead.

SSIDs cannot contain spaces, passphrases can

dns isn't handled at the moment, use a `post_up` hook, your dhcp client, or whatever else you want to do

nothing is taken down at shutdown (your init should ideally be doing this by executing `ntab down`)

like stab, the style of this scripts configuration was very much inspired by [tinyramfs](https://github.com/illiliti/tinyramfs)
