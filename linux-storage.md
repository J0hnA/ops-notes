# Linux, Réseau CLI & Stockage SAN/NAS

## Réseau, TLS & Perf
```bash
ip -br addr
ip route show table all
ss -tulpn
mtr -r -c 20 <ip>
tcpdump -i any -nn -s0 'host 10.10.10.25 and (port 443 or port 53)' -c 100
openssl s_client -connect host.exemple.fr:443 -servername host.exemple.fr </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -dates

free -h
vmstat 1 10
iostat -xz 1 5
df -hT
df -ih
lsof +L1       # Fichiers supprimés mais toujours verrouillés par un process (disque plein fantôme)
systemctl --failed
journalctl -p 3 -xb
```

## LVM (extension à chaud)
```bash
lsblk -f
pvs; vgs; lvs -a -o +devices
echo 1 > /sys/class/block/sdb/device/rescan
pvresize /dev/sdb
lvextend -r -l +100%FREE /dev/mapper/vg_data-lv_data
```

## SAN iSCSI / FC & Multipath (MPIO)
```bash
# Linux
multipath -ll
multipathd show paths
iscsiadm -m session -P 3
systool -c fc_host -v
rescan-scsi-bus.sh --forcerescan
multipathd resize map <mpath_name>

# Test MTU 9000 sur chaque chemin réseau SAN
ping -c 5 -M do -s 8972 <ip-san>
```

```powershell
# Windows Server MPIO
mpclaim -s -d
Get-MSDSMGlobalDefaultLoadBalancePolicy
Get-InitiatorPort
Get-IscsiSession
```
- Valider que chaque LUN a au moins 2 chemins actifs (`Active/Optimized` + pair) et aligner `round-robin` / ALUA selon la baie.

## NAS NFS, Nginx, Docker & Pare-feu
```bash
showmount -e <ip-nas>
mount | grep nfs
nfsstat -c
# En virtualisation sur NFS : VLAN Stockage dédié, nconnect=4 si supporté, no_root_squash limité aux IPs hyperviseurs

nginx -t && systemctl reload nginx
docker ps -a
docker stats --no-stream
docker system df
ufw status verbose
nft list ruleset
```
