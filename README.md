# Home server setup stuff
Uses ansible to setup a home server with docker and these containers:
- traefik
- paperless
- nextcloud
- grafana
- prometheus
- mariadb
- redis

## Apply to home-server
```bash
ansible-playbook site.yml --private-key=~/.ssh/* --tags home-server --diff --limit proxmox_home_server
```

## En/Decrypt secrets
Secret is stored in .vault_pass
```bash
ansible-vault encrypt group_vars/all/default.vault.yml
ansible-vault decrypt group_vars/all/default.vault.yml
```

## Idle-Power-Reduktion (Rolle `idle_power`, Ziel: `proxmox_ryzen`)

Reduziert den Idle-Verbrauch des PVE-Towers (Ryzen 7 5700G):
CPU-Governor (`schedutil`, persistente systemd-Unit), HDD-Spin-Down via
`hdparm -B/-S` (Daten 10 min; Pools ohne Eintrag in `idle_power_pool_roles`
bekommen den `data`-Fallback), smartd mit `-n standby,q` (kein Wecken der
HDDs durch den 30-min-Poll). ZFS-TXG-Batching auf dem Proxmox-Host ist
zurückgenommen: der frühere **globale** Modul-Param (txg=1800 via tmpfiles.d)
traf auch SSD-Pool (LXC-Rootfs) und blockierte docker in jedem LXC
(hung-task in zfs_freesp/zfs_setattr) — auf dem Host revertiert
(txg=5, fixup.md 2026-10-27). Die Rolle schreibt das globale Modul-Param
nie wieder: sie entfernt Legacy-Dateien (`/etc/tmpfiles.d/zfs-txg-idle.conf*`)
self-healing und setzt Txg-Batching nur noch **per Pool** (`zpool set
txg_timeout`) — das existiert erst ab OpenZFS 2.3 (PVE 9), auf 2.2.x meldet
der Lauf SKIP und ändert nichts. Mischpools mit SSD-Membern ausgeschlossen.
Die `idle-spin`-Unit fällt per `Restart=on-failure`/`RestartSec=15`
fail-soft aus, wenn eine HDD beim Boot noch nicht enumeriert ist
(fixup.md Phase 9b).

Trockenlauf:
```bash
ansible-playbook site.yml --tags idle_power --limit proxmox_ryzen --check --diff
```

Anwenden:
```bash
ansible-playbook site.yml --tags idle_power --limit proxmox_ryzen
```

Wichtige Defaults (Rolle `roles/idle_power/defaults/main.yml`):
- `idle_power_pool_roles` Pool-Namen aus `zpool list` setzen (backup/boot/data)
- `idle_power_txg_pools_timeout` = Sekunden pro reiner HDD-Pool (default 1800);
  `idle_power_txg_pools_enable: false` schaltet das Batching komplett aus

### Backup-Interaktion (Stand 2026-10-27, fixup.md)
Der Pool **HDD-2TB** existiert nicht mehr (`zpool list` zeigt HDD-Big +
SSD-Pool; fixup.md Phase 9a klärt Disable vs. Neuaufbau der Import-Unit).
Borg-Repos/Backups wandern über die neue vzdump-/mp0-Strecke nach
`HDD-Big/backups` — das Backup-Fenster (01:05) weckt damit HDD-Big, das
durch die VM-Disk-Passthroughs (VM-Rootvol, /opt) ohnehin beschrieben wird.
Ablauf unverändert: 01:05 Wecken -> Backup -> +10 min parkt der Pool
wieder. `pool_status.sh` (20:00, Telegram-Report) liest nur RAM-Metadaten
und weckt nicht. smartd weckt dank `-n standby,q` nicht beim 30-min-Poll.

Pool-Rollen sind als Defaults gesetzt: HDD-Big=data (10 min),
SSD-Pool=boot (nie).

## NVIDIA GPU

Der NVIDIA-Treiber (RTX 3070 Ti) auf dem Proxmox-Host wird **manuell**
installiert/geupdatet — NICHT mehr per Ansible (frühere Rolle `nvidia_driver`
entfernt, 2026-12-22). Der laufende Treiber-Stack (Host + Userspace-Overlay in
CT 102) bleibt unverändert im System.

Vom Ansible verwaltet bleibt nur die **Passthrough-Infrastruktur**
(`proxmox_host`-Rolle, Ziel `proxmox_ryzen`): Device-Nodes zur Boot-Zeit
(`/etc/modules`, nvidia-modeset-Node-Service), LXC-102-Device-Passthrough
(`/dev/dri`, nvidia-majors, uinput/fuse) und Char-Device-Reparatur im CT.
Wolf (games-on-whales) im CT 102 konsumiert genau diese Nodes.

Dry-run:
```bash
ansible-playbook site.yml --limit proxmox_ryzen --check --diff
```

### DRM-Nummerierung nach Kernel 7.0 (PVE 9.3, 2027-01-01)

Kernel 7.0 hat die `/dev/dri`-Nummerierung auf ryzen gedreht (live verifiziert):

| Gerät | PCI | vor 9.3 | seit 9.3 |
|---|---|---|---|
| RTX 3070 Ti | `01:00.0` | card0 / renderD129 | card1 / renderD128 |
| AMD Cezanne iGPU | `0a:00.0` | card1 / renderD128 | card2 / renderD129 |

Deshalb adressiert jeder Consumer seine GPU per **by-path**-Pfad
(`/dev/dri/by-path/pci-0000:01:00.0-render`), nie per renderD-Nummer. Der CT
bindet den ganzen `/dev/dri`-Baum (ein Verzeichnis-Bind, `c 226:*`), damit die
by-path-Symlinks im Gast ankommen; einzelne Node-Pins würden die umnummerierten
Knoten maskieren — Wolf (NVENC) liefe, jellyfin (VAAPI) bräche. Ausnahme:
**privilegierte** Docker-Container wie jellyfin bekommen im Container nur die
Roh-Nodes neu angelegt, keine by-path-Symlinks — dort bleibt
`VaapiDevice=/dev/dri/renderD129` stehen und muss nach einem weiteren
Nummernwechsel erneut geprüft werden.

## Wolf (games-on-whales, CT 102)

`roles/home-server/tasks/wolf.yml` (Tag `wolf`) deployt `/opt/wolf/compose.yml`
aus `templates/wolf/compose.yml.j2` und startet den Stack. Die Host-
Voraussetzungen prüft der erste Task selbst und bricht mit `MISSING ...` ab,
statt Wolf ohne GPU zu starten: Bind-Mounts `/mnt/dev` -> `/dev` und
`/mnt/udev` -> `/run/udev` (aktuell Runtime-Units ohne fstab/Fragment — nach
einem CT-Reboot neu setzen) sowie das Docker-Volume `nvidia-driver-vol`
(GOW-Treiber-Userspace). `/opt/wolf/wolf-cfg` ist Runtime-State (TLS-Key/Cert,
Pairing, `config.toml`) und wird nicht getemplatet. Der Render-Node kommt aus
`wolf_render_node` (`group_vars/ryzen_home_server/all.yml`, by-path).

Trockenlauf:
```bash
ansible-playbook site.yml --limit ryzen_home_server --tags wolf --check --diff
```

Anwenden:
```bash
ansible-playbook site.yml --limit ryzen_home_server --tags wolf
```
