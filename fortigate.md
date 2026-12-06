# FortiGate (FortiOS)

## État & routage
```text
get system status
get system performance status
diagnose sys top 2 20
get system arp
get router info routing-table all
get router info routing-table details 10.20.30.0/24
get router info ospf neighbor
get router info bgp summary
```

## Debug flow (voir quelle règle/route/NAT droppe le flux)
```text
diagnose debug reset
diagnose debug flow filter clear
diagnose debug flow filter addr 10.10.10.25
diagnose debug flow filter port 443
diagnose debug flow show function-name enable
diagnose debug flow show iprope enable
diagnose debug console timestamp enable
diagnose debug flow trace start 20
diagnose debug enable

# Toujours couper après capture :
diagnose debug disable
diagnose debug reset
```

## Sniffer & sessions
```text
diagnose sniffer packet any 'host 10.10.10.25 and port 443' 4 50 l
# Verbo 4 = interface + entête ; Verbo 6 = hex pour fgt2eth.pl (Wireshark)

diagnose sys session filter clear
diagnose sys session filter src 10.10.10.25
diagnose sys session filter dport 443
diagnose sys session list
# Purge uniquement après filtre précis (sinon coupe toutes les sessions) :
diagnose sys session clear
diagnose sys session filter clear
```

## VPN IPsec, HA & SD-WAN
```text
diagnose vpn ike gateway list
diagnose vpn tunnel list
diagnose vpn tunnel up <phase2-name>
diagnose vpn tunnel reset <phase2-name>
diagnose vpn ike gateway flush name <phase1-name>

# Debug IKE ciblé sur un pair
diagnose debug reset
diagnose vpn ike log-filter clear
diagnose vpn ike log-filter dst-addr4 203.0.113.10
diagnose debug application ike -1
diagnose debug enable

# HA & SD-WAN
get system ha status
diagnose sys ha checksum cluster
diagnose sys sdwan health-check
diagnose sys sdwan member
diagnose sys sdwan service
```

## Durcissement rapide
- Zéro HTTP/Telnet/SNMPv1-v2c sur `allowaccess` ; `trusted-hosts` sur tous les admins ; MFA sur admins et VPN.
- Logs activés sur la règle Deny implicite vers FortiAnalyzer / Syslog.
- Limiter l'exposition SSL-VPN (préférer IPsec IKEv2 / ZTNA selon CVE actives).
