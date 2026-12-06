# Proxmox VE, V2V & PBS

## `qm` / `pct` / Cluster & Quorum
```bash
qm list
qm unlock <vmid>                 # VM figée après backup interrompu
qm agent <vmid> ping
qm agent <vmid> network-get-interfaces
pct list
pct enter <ctid>

# Quorum Corosync : cluster 2 nœuds sans QDevice = 1/2 (50 %), HA bloquée en lecture seule
# Toujours mettre un QDevice (3e vote sur NAS/bastion)
pvecm status
corosync-quorumtool -s
pvecm expected 1                  # Urgence uniquement après avoir vérifié l'autre nœud éteint

# Relancer la console web sans toucher aux VMs
systemctl restart pvedaemon pveproxy pvestatd
```

## Bascule V2V VMware -> Proxmox (pièges vécus en prod)
- **Connexion import** : pointer l'Import Wizard sur chaque hôte ESXi en direct plutôt que le vCenter (5 à 10x plus rapide).
- **Snapshots VMware** : tout consolider/supprimer avant import.
- **BitLocker** : suspendre/désactiver avant coupure ; VM UEFI = `--bios ovmf` + `efidisk0` (+ `tpmstate0` si vTPM).
- **Windows BSOD `INACCESSIBLE_BOOT_DEVICE`** : si `virtio-win-guest-tools` n'était pas installé avant migration, booter le disque OS en **SATA**, ajouter un disque factice **1 Go en VirtIO SCSI**, installer `virtio-win-guest-tools.exe`, éteindre, supprimer le disque 1 Go, repasser l'OS en `scsi0` VirtIO SCSI.
- **IP fixe bloquée sous Windows (`vmxnet3` fantôme)** :
  ```cmd
  set devmgr_show_nonpresent_devices=1
  start devmgmt.msc
  ```
  Afficher les périphériques cachés -> désinstaller l'ancienne carte `vmxnet3` avant de remettre l'IP.
- **Linux NIC & vieux noyaux RHEL/CentOS** : `ens192` devient souvent `ens18` (adapter Netplan/`ifcfg`) ; si `dracut-initqueue timeout`, booter en SATA ou SystemRescue puis :
  ```bash
  dracut --force --add-drivers "virtio_pci virtio_blk virtio_scsi virtio_net"
  ```
- **Active Directory & SQL** : jamais de V2V sur un DC (monter un nouveau DC propre sur Proxmox + transfert FSMO) ; arrêter proprement les services SQL avant import final.

## Proxmox Backup Server (PBS) & ZFS
```bash
proxmox-backup-manager datastore list
proxmox-backup-manager verify <datastore> --ignore-verified false
proxmox-backup-manager sync-job run <job-id>
proxmox-backup-client prune vm/101 --keep-daily 7 --keep-weekly 4 --dry-run true --repository <repo>
proxmox-backup-manager garbage-collect start <datastore>
# Prune supprime les index ; l'espace disque est libéré uniquement après GC (>24h05)
```

```bash
# Plafonner l'ARC ZFS pour éviter l'OOM-Killer sur les VMs KVM (ex. max 8 Go)
cat <<'EOF' > /etc/modprobe.d/zfs.conf
options zfs zfs_arc_min=2147483648
options zfs zfs_arc_max=8589934592
EOF
update-initramfs -u -k all
zpool status -v
zpool iostat -v 2 5
arcstat 1 5
# Création pool : ashift=12, compression=lz4, atime=off, SSD avec PLP pour charges VM/BDD
```
