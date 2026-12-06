# PRA, Sauvegardes Immuables & Rollback Bascule

## Règle 3-2-1-1-0 & Immuabilité
- **3** copies, **2** supports différents, **1** hors site, **1** **immuable ou Air-Gap** (non supprimable même avec un compte `Domain Admin`), **0** erreur aux vérifications.
- **Veeam** : serveur Veeam hors domaine AD (workgroup durci) + dépôt principal Hardened Linux Repository (XFS immuable) + copie S3 Object Lock (OVHcloud/Scaleway).
- **PBS** : serveur PBS hors AD + token client limité à `DatastoreBackup` (pas de droit delete) + **Sync Job Pull** initié depuis un second PBS distant / verrouillage rétention.
- **M365** : la corbeille/rétention Microsoft ne remplace pas une sauvegarde externe (Exchange, SharePoint, OneDrive, Teams).

## Test réel de restauration (à faire tous les trimestres)
1. Monter un VLAN ou switch virtuel **strictement isolé** (aucune passerelle vers la prod, évite conflit IP/AD).
2. Restaurer depuis la copie immuable / hors site en chronométrant l'heure de début et l'heure service UP (**RTO mesuré**).
3. Vérifier boot OS, ouverture réelle de l'applicatif/BDD et date des dernières données (**RPO mesuré**).
4. Conserver la preuve horodatée (utile audits NIS2 et renouvellement assurance cyber), puis détruire la bulle isolée.

## Onduleurs (APC / Eaton)
- Cartes NMC/SNMP sur VLAN Admin uniquement ; alerte perte secteur + seuil batterie faible.
- Séquence d'arrêt ordonné avant épuisement batterie : VMs -> hyperviseurs -> stockage SAN/NAS -> switchs.

## Bascule prod : Go / No-Go & Rollback en 5 minutes
- Fixer une **heure limite Go / No-Go** avant le début de la fenêtre de coupure.
- Prendre une sauvegarde valide juste avant T0.
- **Laisser les VMs sources ÉTEINTES et INTACTES** sur l'ancienne infra pendant toute la VSR (ne rien supprimer le jour J).
- Si blocage non résolu à l'heure Go / No-Go :
  1. Éteindre les nouvelles VMs / désactiver les nouveaux liens.
  2. Rallumer les VMs sources intactes sur l'ancienne infra.
  3. Reprise immédiate sans perte de données.
