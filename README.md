# Torrenting stack in a Proxmox LXC

VPN-isolated qBittorrent with Portainer, Radarr, Sonarr, Prowlarr, Seerr, Bazarr and FlareSolverr. Tailscale provides optional remote management. Use only for content you have permission to download or share.

Updated 11 December 2026 from a running deployment. All credentials, private addresses and device identifiers have been omitted.

## Architecture

- Proxmox VE → Debian 12 LXC → Docker Engine / Compose → Portainer.
- qBittorrent shares Gluetun's network namespace; its Web UI is published by Gluetun.
- Management services use a separate Docker bridge called `mynetwork` and normal internet routing.
- A single host bind mount appears as `/shared_data` throughout the download and media services, enabling hardlinks where supported.
- Portainer and Tailscale run separately from the application stack.

## 1. Create the LXC

The reference deployment uses 4 vCPUs, 4096 MiB RAM, 512 MiB swap, an 80 GiB root disk, Debian 12, nesting and automatic boot. Choose your own CT ID, storage pool, bridge, LAN IP and gateway. The existing deployment is **privileged**, not unprivileged. This is a compatibility choice, not a security recommendation: privileged containers and root-running Docker workloads weaken host isolation. Prefer an unprivileged LXC or VM if your configuration supports it; UID/GID mapping must then be adjusted.

On the Proxmox host, create the container through the UI using a Debian 12 template. Enable nesting and configure the following settings (example fragment, not a complete CT configuration):

```conf
cores: 4
memory: 4096
swap: 512
onboot: 1
features: nesting=1
mp0: /mnt/shared_data,mp=/shared_data
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```

Ensure /dev/net/tun exists on the host (load the tun module if necessary). Stop the CT before editing its configuration and restart it afterwards. The live CT also has an unconfined AppArmor profile, unrestricted device access and legacy USB passthrough entries; these are deliberately not reproduced as defaults. If Docker is blocked by LXC security policy, diagnose the specific restriction rather than granting blanket access. The reference configuration was not tested on a freshly created hardened CT.

### Shared storage

For a **new, empty** media directory on a privileged CT, the live storage convention is UID 0, GID 3000 and setgid directories:

```bash
install -d -o 0 -g 3000 -m 2775 /mnt/shared_data
install -d -o 0 -g 3000 -m 2775 /mnt/shared_data/{Downloads,Movies,Shows}
```

Run this on the Proxmox host using Bash. Do not recursively change ownership of existing media without checking other consumers (e.g. Jellyfin). A non-root deployment should use an appropriate non-root PUID and mapped PGID instead. Ensure all media applications can read and write their required paths.

## 2. Install Docker inside Debian

Run as root inside the CT:

```bash
apt update
apt install -y ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
. /etc/os-release
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $VERSION_CODENAME stable" > /etc/apt/sources.list.d/docker.list
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
docker compose version
```

Reference runtime: Docker 29.2.0 and Compose 2.40.2. Versions and image tags may change; test upgrades and pin versions/digests for reproducibility.

## 3. Install Portainer

```bash
docker volume create portainer_data
docker run -d --name portainer --restart=always \
  -p 8000:8000 -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:lts
```

Open `https://<CT_IP>:9443` and create your administrator account. Port 8000 is used for Edge Agent connectivity and may be omitted if unused. Docker socket access grants extensive control over Docker; restrict Portainer to trusted management clients.

## 4. Optional Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
systemctl enable --now tailscaled
tailscale up
```

Authenticate with your own account. Use your own MagicDNS hostname or Tailscale address. Restrict access with tailnet policy and LAN firewall rules; do not forward management ports from the public internet. Tailscale does not replace Gluetun's VPN for peer traffic.

## 5. Deploy the Portainer stack

In Portainer, select **Stacks → Add stack**, name it `torrenting`, and paste the Compose configuration below. Add the following environment variables in the Portainer stack editor (never commit their values):

| Variable | Value |
|---|---|
| TZ | e.g. Australia/Melbourne |
| VPN_PRIVATE_KEY | Your WireGuard private key |
| VPN_ADDRESSES | Your provider-assigned WireGuard address/CIDR |
| VPN_SERVER | Your chosen Surfshark server hostname |

The reference uses Surfshark WireGuard; adapt Gluetun settings for other providers. Secrets supplied as environment variables are visible to Docker administrators. Protect Portainer backups and Docker access.

Create the external volume before first deployment (`docker volume create torrenting_seerr-config`). The external volume preserves Seerr data separately from the stack lifecycle. For migrations, verify the existing volume name before proceeding.

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun:latest
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun
    environment:
      TZ: ${TZ:-Australia/Melbourne}
      VPN_SERVICE_PROVIDER: surfshark
      VPN_TYPE: wireguard
      WIREGUARD_PRIVATE_KEY: ${VPN_PRIVATE_KEY:?required}
      WIREGUARD_ADDRESSES: ${VPN_ADDRESSES:?required}
      SERVER_HOSTNAMES: ${VPN_SERVER:?required}
      DNS: "162.252.172.57,149.154.159.92"
    ports:
      - "5080:5080"
    volumes:
      - gluetun-config:/gluetun
    restart: unless-stopped

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    network_mode: "service:gluetun"
    environment:
      PUID: "0"
      PGID: "3000"
      TZ: ${TZ:-Australia/Melbourne}
      WEBUI_PORT: "5080"
    volumes:
      - qbittorrent-config:/config
      - /shared_data:/shared_data:rw
    depends_on:
      - gluetun
    restart: unless-stopped

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    networks:
      - mynetwork
    environment:
      PUID: "0"
      PGID: "3000"
      TZ: ${TZ:-Australia/Melbourne}
    ports:
      - "7878:7878"
    volumes:
      - radarr-config:/config
      - /shared_data:/shared_data:rw
    restart: unless-stopped

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    networks:
      - mynetwork
    environment:
      PUID: "0"
      PGID: "3000"
      TZ: ${TZ:-Australia/Melbourne}
    ports:
      - "8989:8989"
    volumes:
      - sonarr-config:/config
      - /shared_data:/shared_data:rw
    restart: unless-stopped

  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    networks:
      - mynetwork
    environment:
      PUID: "0"
      PGID: "3000"
      TZ: ${TZ:-Australia/Melbourne}
    ports:
      - "9696:9696"
    volumes:
      - prowlarr-config:/config
      - /shared_data:/shared_data:rw
    restart: unless-stopped

  bazarr:
    image: lscr.io/linuxserver/bazarr:latest
    container_name: bazarr
    networks:
      - mynetwork
    environment:
      PUID: "0"
      PGID: "3000"
      TZ: ${TZ:-Australia/Melbourne}
    ports:
      - "6767:6767"
    volumes:
      - bazarr-config:/config
      - /shared_data:/shared_data:rw
    restart: unless-stopped

  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    container_name: seerr
    init: true
    networks:
      mynetwork:
        aliases:
          - jellyseerr
    environment:
      LOG_LEVEL: info
      TZ: ${TZ:-Australia/Melbourne}
    ports:
      - "5055:5055"
    volumes:
      - seerr-config:/app/config
    restart: unless-stopped

  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    networks:
      - mynetwork
    environment:
      LOG_LEVEL: info
      TZ: ${TZ:-Australia/Melbourne}
    ports:
      - "8191:8191"
    restart: unless-stopped

volumes:
  seerr-config:
    external: true
    name: torrenting_seerr-config
  radarr-config:
  sonarr-config:
  prowlarr-config:
  qbittorrent-config:
  gluetun-config:
  bazarr-config:

networks:
  mynetwork:
    external: false
```

The unused legacy jellyseerr volume declaration was omitted from this example; existing volumes are not deleted. The published ports bind broadly by default, as in the reference deployment. Restrict access using host/CT firewall rules and tailnet policy.

## 6. Configure the applications

| Service | Address |
|---|---|
| Portainer | https://<CT_IP>:9443 |
| qBittorrent | http://<CT_IP>:5080 |
| Radarr | http://<CT_IP>:7878 |
| Sonarr | http://<CT_IP>:8989 |
| Prowlarr | http://<CT_IP>:9696 |
| Seerr | http://<CT_IP>:5055 |
| FlareSolverr | http://<CT_IP>:8191 |
| Bazarr | http://<CT_IP>:6767 |

- qBittorrent: change the initial Web UI password; in Advanced settings bind **Network interface** to `tun0` (verify the interface actually exists first). Set default save path to `/shared_data/Downloads`. If using incomplete downloads, choose a path under that same bind mount, not an unmapped container directory. Do not expose the Web UI publicly or disable authentication.
- Radarr/Sonarr: use `<CT_IP>` and port 5080 for qBittorrent, with its Web UI credentials. Gluetun is on the default network and the *arr services are on mynetwork, so its service name does not resolve directly from them. Choose distinct download categories and root folders `/shared_data/Movies` and `/shared_data/Shows`. Enable completed download handling and hardlinks if appropriate.
- Prowlarr: add your own permitted indexers and connect Radarr at `http://radarr:7878` and Sonarr at `http://sonarr:8989` using their own API keys. Configure FlareSolverr at `http://flaresolverr:8191` only where required and permitted.
- Seerr: connect your media server using its own address and authentication, then Radarr and Sonarr via their Docker service names and API keys.
- Bazarr: connect to Radarr and Sonarr via their service names, select subtitle providers, and use the same media paths.

## 7. Verify isolation and persistence

```bash
docker ps
docker logs --tail 50 gluetun
docker exec gluetun ip -brief link
docker inspect qbittorrent --format '{{.HostConfig.NetworkMode}}'
docker inspect gluetun --format '{{.Id}}'
docker exec qbittorrent curl -fsS https://api.ipify.org
curl -fsS https://api.ipify.org
```

Check that the namespace ID matches Gluetun, the tunnel is up and the qBittorrent public IP is the expected VPN exit rather than the CT's normal public IP. If curl is unavailable in qBittorrent, use an equivalent diagnostic within its network namespace. These checks alone do not prove leak protection: test loss of the VPN connection in a controlled maintenance window with downloads paused, verifying that peer traffic cannot escape. Gluetun's firewall and qBittorrent's interface binding provide separate safeguards. A VPN does not guarantee anonymity. After recreating Gluetun, recreate qBittorrent if necessary so it joins the new namespace. Verify after reboot and after image updates.

## 8. Maintenance and backups

Use Portainer to manage and update the stack. Back up Portainer data, application configuration volumes and the LXC. Proxmox bind-mounted media is not included in ordinary CT backups; back up shared data separately. Protect backups containing VPN credentials, application credentials or API tokens. Avoid deleting volumes during updates. Verify the tunnel and application connectivity after each change.

### Optional separate services

The reference host also runs an experimental Cinephage 0.18.1 deployment on port 3000, outside the Portainer torrenting stack. It is not required and is intentionally not included in this Compose file.

This guide reproduces the observed main stack layout with sanitised variables and safer setup guidance. It does not include personal application databases, API keys, indexer lists, media inventories or Tailscale configuration. A fresh installation has not been executed as part of this documentation update.
