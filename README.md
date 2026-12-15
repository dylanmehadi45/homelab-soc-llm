# Homelab SOC avec LLM intégré

Projet en binôme : construction d'un SOC (Security Operations Center) sur Proxmox VE avec Wazuh, et intégration d'un LLM local (Ollama) pour le triage et l'enrichissement des alertes.

- Partie SOC : infrastructure Proxmox, réseau segmenté, OPNsense, Wazuh, scénarios d'attaque, règles de détection.
- Partie LLM : Ollama, script d'intégration avec les alertes Wazuh, prompts de triage, d'enrichissement et de fiche d'incident.

Période : du 3 au 31 décembre 2026.

## Environnement

| Élément | Valeur |
|---|---|
| Machine hôte | AMD Ryzen 5 7500F (6 cœurs, 12 threads), 32 Go de RAM, SSD NVMe |
| Hyperviseur hôte | VMware Workstation Pro 26H1 (Windows 11), route permanente 10.10.10.0/24 via 192.168.5.20 pour joindre la zone SOC |
| Proxmox VE | 9.3.1 (ISO 9.3-1), dans une VM VMware avec virtualisation imbriquée |
| VM Proxmox | 8 vCPU, 24 Go de RAM (20 Go jusqu'au 15 décembre), disque de 250 Go, réseau NAT |
| Adresse de Proxmox | 192.168.5.10/24, passerelle et DNS 192.168.5.2 (NAT VMware VMnet8), route 100.64.0.0/10 via 192.168.5.20 pour les réponses aux clients Tailscale |

## Plan réseau

| Bridge | Zone | Sous-réseau | Rôle |
|---|---|---|---|
| vmbr0 | Administration et WAN | 192.168.5.0/24 | Accès à Proxmox, WAN d'OPNsense |
| vmbr1 | SOC | 10.10.10.0/24 | Wazuh (10.10.10.10), LLM |
| vmbr2 | Victimes | 10.10.20.0/24 | Ubuntu Server (10.10.20.10), Windows |
| vmbr3 | Attaquant | 10.10.30.0/24 | Kali Linux (10.10.30.10 prévu) |

## VM OPNsense (VM 100)

OPNsense 26.7.10p2 (installé en 26.7, mis à jour le 5 décembre 2026), 2 vCPU, 2 Go de RAM, disque de 16 Go.

| Carte | Bridge | Adresse MAC | Rôle prévu |
|---|---|---|---|
| net0 | vmbr0 | BC:24:11:0D:DC:C1 | WAN |
| net1 | vmbr1 | BC:24:11:9F:FD:F8 | SOC |
| net2 | vmbr2 | BC:24:11:41:C4:61 | Victimes |
| net3 | vmbr3 | BC:24:11:53:7F:B9 | Attaquant |

| Interface OPNsense | Carte | Adresse | DHCP |
|---|---|---|---|
| WAN | vtnet0 | 192.168.5.20/24, passerelle 192.168.5.2 | Non |
| LAN, description SOC | vtnet1 | 10.10.10.1/24 | 10.10.10.100 à 10.10.10.200 |
| OPT1, description VICTIMES | vtnet2 | 10.10.20.1/24 | 10.10.20.100 à 10.10.20.200 |
| OPT2, description ATTAQUANT | vtnet3 | 10.10.30.1/24 | 10.10.30.100 à 10.10.30.200 |
| OPT3, description TAILSCALE | tailscale0 | 100.122.71.6 (attribuée par Tailscale, plage 100.64.0.0/10) | Non |

Administration : https://192.168.5.20, autorisée uniquement depuis 192.168.5.1 (PC hôte) par une règle WAN journalisée. Le blocage des réseaux RFC1918 est désactivé sur le WAN, car celui-ci est relié au réseau NAT de VMware et non directement à Internet.

## Organisation du dépôt

```
docs/
  captures/
    00-planning/   Tableaux de suivi monday.com
    01-proxmox/    Installation de VMware et de Proxmox VE
    02-reseau/     Bridges et segmentation réseau
    03-opnsense/   Installation et configuration du pare-feu OPNsense
    04-tailscale/  Accès à distance du binôme via Tailscale
    05-ubuntu-victime/  Victime Linux et ouverture d'Internet pour la zone Victimes
    06-kali/       Machine attaquante Kali Linux
    07-wazuh/      SIEM Wazuh dans la zone SOC
  checklist.md     Avancement du projet, tâche par tâche
  depannage/       Problèmes rencontrés, cause et correction
  journaux/        Sorties de commandes et d'installations
```

## Journal

| Date | Étape | Statut |
|---|---|---|
| 3 décembre 2026 | Cadrage, architecture, planning sur monday.com | Terminé |
| 5 décembre 2026 | Installation de VMware Workstation Pro et de Proxmox VE 9.3 | Terminé |
| 5 décembre 2026 | Vérification de la virtualisation imbriquée (8 cœurs avec svm) | Terminé |
| 5 décembre 2026 | Configuration des dépôts (Debian, pve-no-subscription) et mise à jour, noyau 7.0.14-32 | Terminé |
| 5 décembre 2026 | Redémarrage, noyau 7.0.14-32-pve actif (vérifié avec uname -r) | Terminé |
| 5 décembre 2026 | Création des bridges vmbr1 (SOC), vmbr2 (Victimes), vmbr3 (Attaquant), sans IP ni port physique | Terminé |
| 5 décembre 2026 | Création de la VM OPNsense (VM 100) avec quatre cartes VirtIO | Terminé |
| 5 décembre 2026 | Installation d'OPNsense 26.7 (UFS), attribution des interfaces et adressage | Terminé |
| 5 décembre 2026 | Dépannage du WAN (adresse DHCP conservée, voir docs/depannage), assistant de configuration | Terminé |
| 5 décembre 2026 | Règle WAN : accès HTTPS à l'administration d'OPNsense depuis le PC hôte uniquement (192.168.5.1), journalisée | Terminé |
| 5 décembre 2026 | Mise à jour d'OPNsense en 26.7.10p2, installation du plugin os-tailscale 1.4 (Tailscale 1.104.7) | Terminé |
| 5 décembre 2026 | Tailscale sur OPNsense (100.122.71.6) : routes annoncées 10.10.10.0/24 et 192.168.5.10/32, interface TAILSCALE assignée | Terminé |
| 5 décembre 2026 | Proxmox : route de retour permanente 100.64.0.0/10 via 192.168.5.20 | Terminé |
| 5 décembre 2026 | Compte Proxmox du binôme (realm pve) avec droits limités à son pool, au stockage et au bridge vmbr1 | Terminé |
| 5 décembre 2026 | Règles TAILSCALE journalisées : binôme vers Proxmox (TCP 8006) et vers la zone SOC | Terminé |
| 5 décembre 2026 | Binôme invité dans le réseau Tailscale, accès à Proxmox validé à distance | Terminé |
| 6 décembre 2026 | Alias RFC1918, règles VICTIMES : DNS vers OPNsense et Internet uniquement | Terminé |
| 6 décembre 2026 | VM 201 ubuntu-victime créée (Ubuntu Server 26.04.1, 2 vCPU, 2 Go, 30 Go, vmbr2) | Terminé |
| 6 décembre 2026 | Ubuntu installé : IP fixe 10.10.20.10, OpenSSH avec mot de passe (volontaire, scénario de bruteforce), système à jour, agent QEMU, console xterm.js | Terminé |
| 6 décembre 2026 | Règles ATTAQUANT : DNS, accès à la zone Victimes, Internet uniquement | Terminé |
| 6 décembre 2026 | VM 301 kali-attaquant créée (Kali 2026.3, 2 vCPU, 4 Go, 40 Go, vmbr3), installation à faire | En cours |
| 11 décembre 2026 | Priorité donnée à Wazuh (jalon du 12 décembre pour la partie LLM) avant Kali et Windows | Décision |
| 11 décembre 2026 | VM 110 wazuh créée (Ubuntu 26.04.1, 4 vCPU, 8 Go, 80 Go, vmbr1) | Terminé |
| 11 décembre 2026 | Ubuntu installé sur la VM Wazuh : IP 10.10.10.10, OpenSSH, à jour, agent QEMU, console xterm.js | Terminé |
| 11 décembre 2026 | Wazuh 4.14.11 all-in-one installé (indexer, manager, Filebeat, dashboard sur le port 443) en 11 minutes | Terminé |
| 11 décembre 2026 | Accès au dashboard depuis le PC hôte : route Windows et règle WAN | Terminé |
| 11 décembre 2026 | Agent Wazuh 4.14.11 sur ubuntu-victime : enrôlé et connecté au manager après création de la règle VICTIMES vers 10.10.10.10 TCP 1514-1515 (voir docs/depannage/03) | Terminé |
| 11 décembre 2026 | Premier test de détection : trois échecs sudo sur ubuntu-victime remontés dans Threat Hunting (4 échecs d'authentification, ATT&CK T1110.001 Password Guessing et T1548.003 Sudo and Sudo Caching) | Terminé |
| 11 décembre 2026 | Compte Wazuh binome-llm en lecture seule (rôle indexer soc_lecture_seule, rôle serveur readonly), connexion testée | Terminé |
| 11 décembre 2026 | L'API de l'indexer n'écoute que sur 127.0.0.1:9200. Choix à faire avec le binôme pour transmettre les alertes au LLM : intégration Wazuh (proposée) ou ouverture de l'API à la zone SOC | À décider |
| 15 décembre 2026 | Installation de Kali interrompue par la saturation du disque du PC hôte (voir docs/depannage/04), puis refaite en Graphical install : Kali 2026.3, Xfce, 10.10.30.10, utilisateur attaquant, nom de machine kali-attaquante | Terminé |
| 15 décembre 2026 | Syslog OPNsense vers Wazuh ; scénario 1 (scan nmap depuis Kali) détecté ; faux positifs de la règle 87702 analysés ; règle personnalisée 100100 (T1046) | Terminé |
| 15 décembre 2026 | Scénario 2 : bruteforce SSH réussi (mot de passe faible volontaire) ; succès journalisé avant les échecs ; règles 100101 et 100102 (niveau 13) | Terminé |
| 15 décembre 2026 | Scénario 3 : élévation de privilèges par sudo find -exec (compte stagiaire) ; règle 100103 (niveau 12) testée avec wazuh-logtest | Terminé |
| 15 décembre 2026 | Snapshots regles_100100_100103 et apres_scenario3 ; VM Proxmox passée à 24 Go de RAM dans VMware en vue de la VM Windows | Terminé |

## Règles de pare-feu

| Interface | Source | Destination | Service | Rôle |
|---|---|---|---|---|
| WAN | 192.168.5.1/32 | This Firewall | TCP 443 | Administration d'OPNsense depuis le PC hôte |
| WAN | 192.168.5.1/32 | 10.10.10.10/32 | TCP 443 | Dashboard Wazuh depuis le PC hôte |
| TAILSCALE | 100.64.0.0/10 | 192.168.5.10/32 | TCP 8006 | Accès du binôme à Proxmox |
| TAILSCALE | 100.64.0.0/10 | SOC net | Tous | Accès du binôme à la zone SOC |
| SOC | SOC net | Tous | Tous | Règles par défaut d'OPNsense (à restreindre) |
| VICTIMES | VICTIMES net | This Firewall | TCP/UDP 53 | DNS des victimes vers OPNsense |
| VICTIMES | VICTIMES net | 10.10.10.10/32 | TCP 1514-1515 | Agents Wazuh des victimes vers le manager |
| VICTIMES | VICTIMES net | Tout sauf l'alias RFC1918 | Tous | Accès à Internet uniquement, pas aux autres zones ni au réseau domestique |
| ATTAQUANT | ATTAQUANT net | This Firewall | TCP/UDP 53 | DNS de l'attaquant vers OPNsense |
| ATTAQUANT | ATTAQUANT net | VICTIMES net | Tous | Attaques vers la zone Victimes |
| ATTAQUANT | ATTAQUANT net | Tout sauf l'alias RFC1918 | Tous | Accès à Internet uniquement ; zone SOC, Proxmox et réseau domestique inaccessibles |

Toutes les règles ajoutées sont journalisées.

## Décisions d'architecture

| Date | Décision | Raison |
|---|---|---|
| 5 décembre 2026 | Proxmox VE dans une VM VMware Workstation (virtualisation imbriquée) | Ne pas effacer le disque du PC hôte, qui n'a qu'un seul disque |
| 5 décembre 2026 | OPNsense comme pare-feu central entre les zones | Segmentation et journalisation de tous les flux entre zones |
| 5 décembre 2026 | Accès du binôme par Tailscale installé sur OPNsense | Aucun port ouvert sur la box, trafic du binôme filtré et journalisé par le pare-feu |
| 11 décembre 2026 | Wazuh 4.14 (version stable) plutôt que Wazuh 5.0 (Release Candidate) | Version stable et documentée ; format d'alertes connu pour le script du binôme ; Wazuh 5.0 cité comme évolution |
| 5 décembre 2026 | Proposition (à valider avec le binôme) : le LLM tourne sur une VM dédiée dans la zone SOC | Isolation du LLM, ressources réservées, gestion par le binôme dans son pool |

## Comptes et droits Proxmox

| Compte | Chemin | Rôle | Effet |
|---|---|---|---|
| root@pam | / | Administrator | Administration complète (Dylan) |
| Binôme (realm pve) | /pool/pool-llm | PVEVMAdmin | Création et gestion de ses VM et conteneurs |
| Binôme (realm pve) | /storage/local-lvm | PVEDatastoreUser | Création des disques |
| Binôme (realm pve) | /storage/local | PVEDatastoreAdmin | Envoi d'ISO et de modèles de conteneurs |
| Binôme (realm pve) | /sdn/zones/localnetwork/vmbr1 | PVESDNUser | Branchement sur la zone SOC uniquement |

## Comptes Wazuh

| Compte | Rôle indexer | Rôle serveur Wazuh | Effet |
|---|---|---|---|
| admin | all_access (réservé) | administrator | Administration complète (Dylan) |
| binome-llm | soc_lecture_seule : cluster_composite_ops_ro, read sur *, global_tenant en lecture seule | readonly (mapping binome-llm) | Consultation des alertes et tableaux de bord, sans modification |

Le mot de passe de binome-llm a été transmis au binôme hors du dépôt. L'option run_as est active dans /usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml.
