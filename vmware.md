# VMware ESXi / vCenter

## ESXi CLI (`vim-cmd` / `esxcli`)
```bash
vmware -vl
esxcli system maintenanceMode get
esxcli system maintenanceMode set --enable true

# Tuer une VM figée proprement (soft -> hard -> force)
vim-cmd vmsvc/getallvms
vim-cmd vmsvc/power.off <vmid>
esxcli vm process list
esxcli vm process kill --type=soft --world-id=<world_id>
esxcli vm process kill --type=hard --world-id=<world_id>

# ESXi "Not Responding" dans vCenter alors que les VMs tournent (sans coupure VM)
/etc/init.d/hostd restart
/etc/init.d/vpxa restart
```

## Stockage VMFS, locks et snapshots orphelins
```bash
# Snapshots oubliés avant migration ou backup (ne jamais rm, consolider via UI/CLI)
find /vmfs/volumes/ -maxdepth 3 -name "*-0000*.vmdk"
vim-cmd vmsvc/snapshot.get <vmid>

# "Failed to lock the file" -> trouver la MAC de l'ESXi ou proxy Veeam HotAdd qui verrouille le VMDK
vmkfstools -D /vmfs/volumes/<datastore>/<vm>/<vm>-flat.vmdk
grep -i "Lock" /var/log/vmkernel.log | tail -n 30

esxcli storage core adapter rescan --all
esxcli storage nmp path list
vmkfstools -i src.vmdk -d thin dst-thin.vmdk
```

## Réseau & Jumbo Frames
```bash
esxcfg-vswitch -l
esxcfg-nics -l
esxcli network vm list

# Valider MTU 9000 sur vmkernel SAN/vMotion (8972 + 28 octets IP/ICMP = 9000)
vmkping -I vmk1 -d -s 8972 <ip-san>

# Capture paquets native ESXi
pktcap-uw --uplink vmnic0 -o /tmp/vmnic0.pcap
pktcap-uw --switchport <port_id> --dir 2 -o /tmp/vm.pcap
```

## VCSA (vCenter Appliance)
```bash
shell.set --enabled true
shell
service-control --status --all

# VCSA lent ou 503 -> souvent /storage/log ou /storage/seat plein à 100 %
df -h
du -sh /storage/log/vmware/* | sort -h
/usr/lib/applmgmt/support/scripts/autogrow.sh

# Vérif expiration certificats VCSA
for s in $(/usr/lib/vmware-vmafd/bin/vecs-cli store list); do
  echo "=== $s ==="
  /usr/lib/vmware-vmafd/bin/vecs-cli entry list --store "$s" --text | grep -E "Alias|Not After"
done

# Débloquer root VCSA
pam_tally2 --user=root --reset   # VCSA 6.7/7.x
faillock --user root --reset     # VCSA 8.x
```

## `esxtop` (seuils à surveiller)
- `%RDY` > 5 % (critique > 10 %) : contention CPU / trop de vCPU alloués
- `%CSTP` > 3 % : réduire le nombre de vCPU sur les VMs concernées
- `DAVG` > 15-20 ms : latence baie SAN/NAS ; `KAVG` > 2 ms : saturation file ESXi
