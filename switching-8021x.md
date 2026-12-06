# Switching L2/L3, 802.1X & VoIP / Teams

## Cisco IOS / IOS-XE
```text
show vlan brief
show interfaces trunk
show spanning-tree summary
show etherchannel summary
show lacp neighbor
show cdp neighbors detail
show lldp neighbors detail

# OSPF : EXSTART/EXCHANGE = mismatch MTU ; INIT/2-WAY = Area/timers/ACL IP 89
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf
```

### Réflexes L2 prod
- Fixer explicitement le Root Bridge RSTP (`spanning-tree vlan <list> priority 4096` cœur primaire, `8192` secondaire).
- Activer `spanning-tree portfast` + `bpduguard enable` sur tous les ports d'accès.
- LACP en `mode active` des deux côtés (même VLAN, vitesse, MTU).

## ArubaOS-Switch / ArubaOS-CX
```text
show vlans
show trunks
show spanning-tree
show lacp
show lldp info remote-device
show port-access authenticator
show port-access clients
show port-access mac-based clients
show radius
```

## 802.1X / MAB (RADIUS / NPS)
```text
show authentication sessions
show authentication sessions interface Gi1/0/15 details
show dot1x all
show mab all
show aaa servers
test aaa group radius <user> <pass> legacy

# Debug ciblé (couper aussitôt avec undebug all)
debug dot1x all
debug mab all
debug radius authentication
```
- Toujours déployer d'abord en mode Monitor (`authentication open`) pour remonter les logs RADIUS sans bloquer la prod, basculer imprimantes/IoT/caméras en MAB, puis enforcer par étage.
- Téléphone IP + PC derrière le même port : `authentication host-mode multi-domain` + LLDP-MED.
- Activer l'auth **machine** (certificat ordinateur) avant ouverture de session Windows, sinon le poste n'a pas de réseau au boot pour contacter le DC.
- Après renouvellement du certificat serveur NPS : ré-associer le nouveau cert dans les Network Policies NPS.

## VoIP & Microsoft Teams
- Exclure les plages média Teams (`13.107.64.0/18`, `52.112.0.0/14`, `52.120.0.0/14` sur **UDP 3478-3481**) de toute inspection SSL/proxy.
- QoS DSCP : Audio `EF (46)` (UDP 50000-50019), Vidéo `AF41 (34)` (UDP 50020-50039), Partage `AF21 (18)` (UDP 50040-50059).
- Direct Routing SBC : SIP TLS `TCP 5061` + SRTP ; tester SDA entrants/sortants et numéros d'urgence (15/17/18/112) à chaque bascule site.
