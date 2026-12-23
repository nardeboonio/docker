# Nardeboon in Docker

[Nardeboon](https://nardeboon.io) is a mesh VPN: it puts all your devices on one secure network, from anywhere, and gets through networks that block VPNs. This image runs a Nardeboon node in a container: a server, a NAS or any Linux host joins your network with one command.

```sh
docker run -d --name nardeboon --network host \
  --cap-add NET_ADMIN --device /dev/net/tun \
  -v nardeboon:/var/lib/nardeboon \
  -e NB_AUTH_KEY=nbk-… \
  --restart unless-stopped \
  nardeboonhq/nardeboon:latest
```

Get an auth key from your dashboard (**Devices → Add device**); it's needed only the first time, since the node keeps its keys in the `nardeboon` volume.

`--network host` puts the host itself on your network, under its own name: your other devices reach its SSH, its web pages and the ports its containers publish, at its Nardeboon address. Without it, only the container joins, and nothing on the host answers there.

If the host runs a firewall such as ufw, let your network in: `sudo ufw allow in on nardeboon0`.

If yours already runs without `--network host`, remove the container (`docker rm -f nardeboon`) and run your command again with it added. The node's keys are in the volume, so it stays the same device, at the same address. Keep its `--hostname` too, or the device takes the host's name.

The same image is on GitHub's registry too, as `ghcr.io/nardeboonio/nardeboon`.

## Settings

| Variable | |
|---|---|
| `NB_AUTH_KEY` | An auth key (`nbk-…`), to join a network the first time. |
| `NB_HOSTNAME` | The device's name (default: the container's hostname; with `--network host` that's the host's own, unless `--hostname` gives another). |
| `NB_ACCEPT_DNS` | `true` to point the container's DNS at Nardeboon (default: `false`). |
| `NB_UP_ARGS` | More for `nardeboon up`, e.g. `--advertise-exit-node` or `--advertise-routes=10.0.0.0/24`. |
| `NB_DAEMON_ARGS` | More for the node itself, e.g. `--log-level debug`. |
| `NB_RELAY_PORT` | Only relay, on this port (see below). |
| `NB_ADDRESSES` | The host's public addresses, comma-separated, where it has more than one. |

The CLI is in the container: `docker exec nardeboon nardeboon status`.

## As an exit node or subnet router

Let the host forward, and keep it so:

```sh
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-ip-forward.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-ip-forward.conf
```

Then restart the host once: Docker [drops forwarded traffic](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-on-a-router) when it had to turn forwarding on itself. On a server that takes its IPv6 route from router advertisements, see [Exit nodes](https://nardeboon.io/docs/guides/exit-nodes#on-linux) before the second line.

If the host runs ufw, allow the forwarded traffic there too, with the host's internet interface in place of `eth0` (for a subnet, the interface on its side): `sudo ufw route allow in on nardeboon0 out on eth0`.

Say what the node offers in `NB_UP_ARGS`:

```sh
docker run -d --name nardeboon --network host \
  --cap-add NET_ADMIN --device /dev/net/tun \
  -v nardeboon:/var/lib/nardeboon \
  -e NB_AUTH_KEY=nbk-… -e NB_UP_ARGS=--advertise-exit-node \
  --restart unless-stopped \
  nardeboonhq/nardeboon:latest
```

Then approve it in your dashboard. [compose.yaml](compose.yaml) has the same for Docker Compose.

## As a relay

A relay only passes traffic on, so it needs nothing of the host: no `NET_ADMIN`, no `/dev/net/tun`, not its network. `NB_RELAY_PORT` (Nardeboon 0.1.68 on) runs it so: UDP at that port and the next one up, and TCP at the one after; publish the three as they are:

```sh
docker run -d --name nardeboon-relay --hostname relay-de \
  -p 28913:28913/udp -p 28914:28914/udp -p 28915:28915/tcp \
  -v nardeboon-relay:/var/lib/nardeboon \
  -e NB_RELAY_PORT=28913 -e NB_AUTH_KEY=nbk-… \
  --restart unless-stopped \
  nardeboonhq/nardeboon:latest
```

The key is a relay key, from Nardeboon; the admin panel gives the whole command, with ports of the relay's own.

On a server with more than one public address, give them all, so peers can use each: `-e NB_ADDRESSES=203.0.113.7,198.51.100.9`. The node sees only the container's own address, and reaches the internet from one of the host's.

## Versions

`latest` is the latest stable release, and each release has its own tag (`nardeboonhq/nardeboon:0.1.67`). New releases get their image within a few hours. The node also updates itself as your network's settings say; a container made anew starts from its image's version.

The image is built here from Nardeboon's signed packages (`pkgs.nardeboon.io`), for amd64 and arm64, and published to Docker Hub and GitHub's registry. Nardeboon itself isn't open source: this repository holds only the image's recipe.

Documentation: [nardeboon.io/docs](https://nardeboon.io/docs).

---

## نردبون در Docker

[نردبون](https://nardeboon.io) همه‌ی دستگاه‌هایتان را در یک شبکه‌ی امن کنار هم می‌گذارد، از هر جا، حتی روی شبکه‌هایی که VPN را می‌بندند. این image یک نود نردبون را در container اجرا می‌کند:

```sh
docker run -d --name nardeboon --network host \
  --cap-add NET_ADMIN --device /dev/net/tun \
  -v nardeboon:/var/lib/nardeboon -e NB_AUTH_KEY=nbk-… \
  --restart unless-stopped nardeboonhq/nardeboon:latest
```

کلید auth را از داشبورد بگیرید (**دستگاه‌ها ← افزودن دستگاه**). فقط بار اول لازم است.

گزینه‌ی ‎`--network host` خود میزبان را با نام خودش وارد شبکه‌تان می‌کند تا دستگاه‌های دیگرتان به SSH، صفحه‌های وب و پورت‌های containerهایش برسند. بدون آن فقط container وارد می‌شود و در آن نشانی چیزی از میزبان جواب نمی‌دهد.

اگر میزبان فایروالی مثل ufw دارد، به شبکه‌تان اجازه‌ی ورود بدهید: `sudo ufw allow in on nardeboon0`

اگر الان بدون ‎`--network host` اجرایش کرده‌اید، container را پاک کنید (`docker rm -f nardeboon`) و دستور خودتان را با آن دوباره بزنید. کلیدهای نود در volume می‌مانند، پس همان دستگاه با همان نشانی می‌ماند. ‎`--hostname` را هم نگه دارید، وگرنه دستگاه نام میزبان را می‌گیرد.

همین image در رجیستری GitHub هم هست: `ghcr.io/nardeboonio/nardeboon`.
