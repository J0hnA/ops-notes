# F5 BIG-IP (LTM / WAF) & Zscaler (ZIA / ZPA)

## F5 BIG-IP (`tmsh`)
```bash
tmsh show sys failover
tmsh show cm sync-status
tmsh show sys connection cs-client-addr 10.10.10.25
tmsh list ltm virtual <vs_name>
tmsh show ltm virtual <vs_name>
tmsh show ltm pool <pool_name> members
tmsh show ltm node <node_name>

# Tester le backend directement depuis le F5
curl -vk https://10.20.20.15:443/health --resolve app.corp.local:443:10.20.20.15

# Capture multi-interfaces F5 (0.0:nnn = nom VLAN, p = flux backend lié)
tcpdump -nni 0.0:nnnp -s0 'host 10.10.10.25 and port 443' -w /var/tmp/f5.pcap
```

### Pièges F5 LTM & WAF (ASM/AWAF)
- **Asymétrie routage** : si la GW du serveur backend n'est pas le F5, activer `snat automap` sur le VS + `X-Forwarded-For` dans le profil HTTP.
- **SSL Bridging** : `Client SSL` + `Server SSL` (vérifier le SNI exigé par le backend).
- **Faux positif WAF (`Support ID`)** :
  ```bash
  tail -f /var/log/ltm
  tail -f /var/log/asm
  ```
  Chercher le `Support ID` dans Event Logs -> créer une exception sur le **paramètre ou l'URL précise uniquement**, jamais en passant toute la policy en *Transparent*.

## Zscaler ZIA / ZPA
- **ZIA sites** : tunnel **GRE** (pas de chiffrement, IP publique fixe obligatoire) ou **IPsec** (ok derrière NAT) depuis Palo Alto/FortiGate vers 2 ZEN.
- **Inspection SSL** : pousser le root cert Zscaler dans Windows + Firefox (`security.enterprise_roots.enabled`) + CLI/Java/Python (`REQUESTS_CA_BUNDLE`, `NODE_EXTRA_CA_CERTS`). Mettre en SSL Bypass les apps à certificate pinning, flux santé/banque, updates OS/EDR.
- **ZPA App Connectors** : trafic uniquement **sortant TCP 443** vers cloud ZPA (zéro port entrant ouvert).
  ```bash
  systemctl status zpa-connector
  journalctl -u zpa-connector -n 100 --no-pager
  dig +short app-interne.corp.local
  nc -zv app-interne.corp.local 443
  ```
- **Piège ZPA** : les flux pare-feu internes doivent autoriser l'**IP de l'App Connector** vers le serveur cible (pas l'IP du poste client). Si deux sites ont des plages IP qui se chevauchent, publier par FQDN et séparer les Server Groups par site.
- **Vérif rapide poste** : ouvrir `https://ip.zscaler.com` + vérifier *Trusted Network* dans ZCC + *More -> Export Logs*.
