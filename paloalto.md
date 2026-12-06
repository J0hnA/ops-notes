# Palo Alto (PAN-OS) & IT/OT

## État, routage & simulation de règle
```text
show system info
show running resource-monitor second last 10
show interface logical
show arp all
show routing route
test routing fib-lookup virtual-router default ip 10.20.30.10
test security-policy-match from Trust to Untrust source 10.10.10.25 destination 8.8.8.8 destination-port 443 protocol 6
test nat-policy-match from Trust to Untrust source 10.10.10.25 destination 8.8.8.8 destination-port 443 protocol 6
```

## Sessions & capture (`packet-diag`)
```text
show session all filter source 10.10.10.25
show session all filter state deny
show session id <session-id>

debug dataplane packet-diag clear all
debug dataplane packet-diag set filter match source 10.10.10.25 destination 10.20.30.10
debug dataplane packet-diag set filter on
show counter global filter packet-filter yes delta yes

debug dataplane packet-diag set capture stage receive file rx.pcap
debug dataplane packet-diag set capture stage drop file drop.pcap
debug dataplane packet-diag set capture on
# Couper aussitôt après test :
debug dataplane packet-diag set capture off
debug dataplane packet-diag set filter off
debug dataplane packet-diag clear all
view-pcap filter-pcap drop.pcap
```

## VPN IPsec & HA
```text
show vpn ike-sa gateway <gw>
show vpn ipsec-sa tunnel <tun>
test vpn ike-sa gateway <gw>
test vpn ipsec-sa tunnel <tun>
less mp-log ikemgr.log

show high-availability state
show config diff
```

## Réflexes IT/OT (Purdue / Usine)
- **Zéro flux direct** IT ou Internet vers automates/IHM (Purdue 0-2) : tout accès passe par un rebond MFA en DMZ 3.5.
- **Jamais de scan actif agressif** (`nmap -sV -A` / Nessus full) sur les VLANs automates : utiliser écoute passive (SPAN/TAP) ou inventaire avec les automaticiens.
- Ports OT fréquents à isoler via `application-default` + App-ID :
  - Modbus TCP `502` (`modbus`)
  - OPC UA `4840` (`opc-ua`)
  - Siemens S7 `102` (`siemens-s7`)
  - EtherNet/IP `44818` / `UDP 2222`
  - BACnet `UDP 47808` (GTB/IoT sur VLAN dédié)
- Activer `Log at Session End` (y compris sur règles `intrazone`/`interzone` surchargées) vers Splunk/SIEM.
