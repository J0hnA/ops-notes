# Splunk SPL, Tufin / AlgoSec & Ansible

## Splunk SPL (audit & run)
```spl
# Palo Alto : top drops / denies
index=firewall sourcetype="pan:traffic" action IN ("drop","deny","reset-both")
| stats count by src_ip, dest_ip, dest_port, app, rule | sort - count | head 50

# Flux IT -> OT à surveiller pendant intégration site
index=firewall sourcetype="pan:traffic" src_zone="Trust-IT" dest_zone="OT-Usine"
| timechart span=1h count by app

# AD : échecs auth (4625) & verrouillages (4740)
index=wineventlog EventCode IN (4625, 4740)
| stats count by EventCode, TargetUserName, IpAddress, ComputerName, FailureReason | sort - count

# AD : création compte (4720), ajout groupe admin (4728/4732/4756), purge logs (1102)
index=wineventlog EventCode IN (4720, 4728, 4732, 4756, 1102)
| table _time, EventCode, SubjectUserName, TargetUserName, Group_Name, ComputerName | sort - _time

# F5 WAF blocages
index=f5 sourcetype="f5:bigip:asm" outcome="blocked"
| stats count by support_id, violation, sig_names, src_ip, uri | sort - count
```
Universal Forwarder Linux (`/opt/splunkforwarder/bin/splunk status` / `list forward-server`) : flux sortant TCP `9997` vers indexeurs.

## Tufin / AlgoSec (demandes de flux sans rejet Sécu)
- Jamais de `Any` (source, destination ou service), même temporaire.
- Toujours vérifier le chemin complet via Topology Path avant de déposer le ticket.
- Séparer flux permanent vs flux temporaire de migration (avec date d'expiration J+30 pour Robocopy/ADMT).
- Nettoyer les règles temporaires / *Shadowed* / *Unused* en fin de VSR.

### Ports réflexes pour les matrices de flux
- AD inter-forêts : TCP/UDP `53, 88, 389, 445, 464`, TCP `135, 636, 3268-3269, 49152-65535`
- Proxmox cluster : TCP `22, 8006, 5403` (QDevice), UDP `5405-5412` (Corosync) ; PBS : TCP `8007`
- ZPA App Connector : TCP `443` sortant uniquement ; Splunk UF : TCP `9997`

## Ansible
```bash
ansible-inventory -i inventory.ini --graph
ansible all -i inventory.ini -m ping
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check --diff --limit srv01
ansible-playbook -i inventory.ini site.yml --tags "hardening,ntp" --ask-vault-pass

# Collections en environnement air-gapped (download sur relais -> install --offline)
ansible-galaxy collection download community.general ansible.posix paloaltonetworks.panos -p ./collections
ansible-galaxy collection install ./collections/*.tar.gz --offline -p ./collections
```
Windows via WinRM Kerberos (jamais 5985 en prod) : `ansible_connection=winrm`, `ansible_port=5986`, `ansible_winrm_transport=kerberos`.
