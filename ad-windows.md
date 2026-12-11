# Active Directory, Convergence, DFS & Print

## Santé AD, NTP, SYSVOL & FSMO
```cmd
dcdiag /v /c /d /e
repadmin /replsummary
repadmin /showrepl * /errorsonly
netdom query fsmo
w32tm /query /status
w32tm /query /peers
w32tm /query /configuration
w32tm /resync /rediscover
dfsrmig /getglobalstate
klist
setspn -X
```
- Horloge décalée > 5 min = Kerberos cassé (`w32tm /stripchart /computer:pool.ntp.org /dataonly /samples:5`).
- PDC Emulator virtualisé : désactiver la synchro horaire de l'hyperviseur (Hyper-V / VMware Tools) et configurer une source NTP externe fiable.
- `dfsrmig` doit être à `Eliminated` (plus de FRS).

## PKI / ADCS & Durcissement ANSSI
```cmd
certutil -ping
certutil -store My
certutil -verify -urlfetch cert.cer
certutil -template
```
- LDAPS (port `636`) : vérifier dans le magasin `My` (`LocalMachine`) la présence d'un certificat valide avec EKU `Server Authentication` (`1.3.6.1.5.5.7.3.1`), clé privée associée et FQDN du DC dans le SAN, puis tester la connexion via `ldp.exe` (SSL coché).
- Vérifier ESC1 (`ENROLLEE_SUPPLIES_SUBJECT` ouvert à `Domain Users`/`Authenticated Users`) et ESC8 (`/certsrv` HTTP sans EPA).
- Priorités durcissement : Tiering (`Domain Admin` jamais loggué sur poste/serveur applicatif), désactiver SMBv1 + NTLMv1 + LLMNR + NBT-NS + Spooler sur les DCs, activer SMB Signing + LDAP Signing/Channel Binding (audit 2887/2889 avant), double rotation `krbtgt` à 24h, groupe `Protected Users`, Windows LAPS.

## Convergence inter-forêts (Trusts, ADMT, M365)
- Flux pare-feu entre DCs source et cible : TCP/UDP `53, 88, 389, 445, 464`, TCP `135, 636, 3268, 3269, 49152-65535` + redirecteurs DNS conditionnels.
```cmd
nltest /domain_trusts /v
nltest /sc_verify:<domaine-cible.local>
```
- Ordre des vagues : Groupes -> Utilisateurs (`SIDHistory`) -> Serveurs de fichiers (traduction ACL en mode *Add* d'abord, puis *Replace* en fin de cohabitation) -> Serveurs applicatifs (attention SPN/gMSA) -> Postes (certificat machine PKI cible pour 802.1X).
- **Entra ID Connect** : réconcilier `ImmutableID` / `mS-DS-ConsistencyGuid` avant synchro, sinon création d'un compte cloud doublon.
- Nettoyer `SIDHistory` après bascule pour éviter le Kerberos Token Bloat (`MaxTokenSize`).

## DFS-N / DFS-R, Robocopy & PrintBRM
```cmd
dfsutil diag viewdfsspace \\domaine.local\Partages
dfsrdiag backlog /rgname:"RG" /rfname:"RF" /sendingmember:SRV1 /receivingmember:SRV2
```
- **DFS-R `Event ID 2213`** après coupure brutale : lancer la commande `ResumeReplication` donnée directement dans l'événement pour reprendre la base JET sans resynchroniser tout le volume.
- **Quota Staging DFS-R** : minimum égal à la somme des **32 plus gros fichiers** du dossier répliqué (sinon backlog bloqué).
- **Copie fichiers sans perte d'ACL** :
  ```cmd
  robocopy "\\SRV-OLD\Data$" "D:\Data" /MIR /COPYALL /SECFIX /R:1 /W:1 /MT:16 /B /NP /LOG+:C:\Temp\robo.log
  ```
- **Serveur d'impression** :
  ```cmd
  %windir%\System32\spool\tools\PrintBrm.exe -B -S \\SRV-OLD -F C:\Temp\print.printerExport
  %windir%\System32\spool\tools\PrintBrm.exe -R -S \\SRV-NEW -F C:\Temp\print.printerExport
  ```
  (Attention aux pilotes Type 3 bloqués par `RestrictDriverInstallationToAdministrators` et aux ports IP `9100` / scan-to-SMB copieurs.)
