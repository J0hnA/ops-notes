# ops-notes

Mémos CLI bruts et pièges terrain rencontrés en prod.

- [`vmware.md`](vmware.md) : `esxcli`, `vim-cmd`, locks `vmkfstools -D`, snapshots, `vmkping`, VCSA, `esxtop`
- [`proxmox.md`](proxmox.md) : `qm`/`pct`, QDevice quorum, bascule V2V Windows/Linux, PBS `verify`/`prune`/`GC`, ZFS `zfs_arc_max`
- [`fortigate.md`](fortigate.md) : `debug flow`, `sniffer`, sessions, IPsec P1/P2, HA, SD-WAN
- [`paloalto.md`](paloalto.md) : `show session`, `test security-policy-match`, `packet-diag` PCAP, IPsec, App-ID IT/OT
- [`f5-zscaler.md`](f5-zscaler.md) : `tmsh`, SNAT AutoMap, WAF `Support ID`, ZIA GRE/IPsec/SSL bypass, ZPA Connector
- [`switching-8021x.md`](switching-8021x.md) : Cisco/Aruba LACP, RSTP, OSPF MTU, 802.1X `authentication open`, Voix LLDP-MED & Teams
- [`ad-windows.md`](ad-windows.md) : `dcdiag`, `repadmin`, FSMO, PKI ESC1/ESC8, inter-forêts `SIDHistory`, DFS-R 2213, `robocopy`, `PrintBrm`
- [`linux-storage.md`](linux-storage.md) : `ss`, `tcpdump`, `lsof +L1`, LVM extend, `multipath`/`iscsiadm`, `mpclaim`, NFS, `ufw`/`nft`
- [`splunk-ansible-tufin.md`](splunk-ansible-tufin.md) : requêtes SPL utiles, ports standard Tufin/AlgoSec, Ansible `--check --diff` / Vault / WinRM
- [`pra-cutover.md`](pra-cutover.md) : règle 3-2-1-1-0, test restauration isolé, onduleurs, jalon Go/No-Go et rollback 5 min
