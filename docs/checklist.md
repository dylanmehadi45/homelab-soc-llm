# Checklist du projet

Mise à jour : 11 décembre 2026

## Cadrage et organisation (3 décembre)

- [x] Prompt d'encadrement du projet (Proxmox, Wazuh, LLM, binôme)
- [x] Architecture cible : zones SOC, Victimes, Attaquant derrière un pare-feu
- [x] Tableaux de suivi monday.com (partie SOC et partie LLM), fin du projet au 31 décembre
- [x] Dépôt GitHub privé homelab-soc-llm (captures, journal, dépannage)

## Infrastructure Proxmox (5 décembre)

- [x] VMware Workstation Pro 26H1 sur le PC hôte (Ryzen 5 7500F, 32 Go, SSD NVMe)
- [x] Hyper-V désactivé pour permettre la virtualisation imbriquée
- [x] VM Proxmox : 8 vCPU, 20 Go de RAM, 250 Go, réseau NAT
- [x] Proxmox VE 9.3.1 installé, IP fixe 192.168.5.10
- [x] Virtualisation imbriquée vérifiée (8 cœurs avec svm)
- [x] Dépôts Debian et pve-no-subscription, mise à jour, noyau 7.0.14-32
- [ ] Snapshot VMware « Proxmox 9.3.1 installé et à jour » (à vérifier)

## Réseau (5 décembre)

- [x] Bridges vmbr1 (SOC), vmbr2 (Victimes), vmbr3 (Attaquant), sans IP ni port physique

## OPNsense (5 décembre)

- [x] VM 100 : 2 vCPU, 2 Go, 16 Go, quatre cartes VirtIO
- [x] OPNsense installé (UFS), puis mis à jour en 26.7.10p2
- [x] Interfaces : WAN 192.168.5.20, SOC 10.10.10.1, VICTIMES 10.10.20.1, ATTAQUANT 10.10.30.1
- [x] DHCP sur les trois zones (.100 à .200)
- [x] Dépannage : IP fixe du WAN non appliquée (corrigé par redémarrage)
- [x] Accès d'administration HTTPS limité au PC hôte (192.168.5.1), journalisé
- [ ] Snapshot Proxmox opnsense_base (à vérifier)
- [ ] Restreindre les règles par défaut de la zone SOC (après Wazuh)
- [ ] Règles entre zones : agents des victimes vers Wazuh, attaquant bloqué vers le SOC (après création des VM)

## Accès à distance (5 décembre)

- [x] Plugin os-tailscale 1.4 sur OPNsense, adresse Tailscale 100.122.71.6
- [x] Routes annoncées et approuvées : 10.10.10.0/24 et 192.168.5.10/32
- [x] Interface TAILSCALE et règles journalisées (Proxmox port 8006, zone SOC)
- [x] Route de retour permanente sur Proxmox (100.64.0.0/10 via 192.168.5.20)
- [x] Binôme invité dans Tailscale, accès à Proxmox validé
- [x] Compte Proxmox du binôme avec droits limités (pool-llm, stockage, vmbr1)
- [ ] Désactiver l'expiration de la clé d'opnsense dans la console Tailscale (à vérifier)
- [ ] Préciser la cause du blocage d'accès du binôme dans le journal de dépannage
- [ ] Règle d'administration d'OPNsense depuis un PC distant de Dylan (si besoin)
- [ ] Mise en veille de Windows désactivée sur le PC hôte

## À venir

- [x] Règles VICTIMES : DNS vers OPNsense et Internet uniquement (alias RFC1918)
- [x] VM 201 Ubuntu Server 26.04.1 (victime Linux) : 10.10.20.10, SSH, à jour, agent QEMU, console xterm.js
- [x] Snapshot base_propre de la VM 201 (disque et mémoire)
- [ ] Comprendre l'échec du DHCP dans la zone Victimes (serveur DHCP d'OPNsense) : il fonctionne dans la zone SOC (10.10.10.166 attribuée à la VM Wazuh), donc à comparer avec la configuration de VICTIMES
- [ ] Optionnel : règle ICMP des victimes vers OPNsense pour le dépannage
- [ ] VM Windows avec Sysmon (victime Windows), zone Victimes (butoir 7 décembre)
- [x] Règles ATTAQUANT : DNS, accès à la zone Victimes, Internet uniquement (! RFC1918)
- [x] VM 301 kali-attaquant créée (Kali 2026.3, 2 vCPU, 4 Go, 40 Go, vmbr3), agent QEMU activé
- [x] VM 301 : pare-feu Proxmox décoché sur net0 (vérifié)
- [ ] VM 301 : Discard sur le disque (à vérifier)
- [ ] Installer Kali (Graphical install, IP fixe 10.10.30.10, passerelle et DNS 10.10.30.1), puis snapshot
- [ ] Retirer l'ISO de la VM 301 après l'installation
- [x] VM 110 Wazuh : Ubuntu 26.04.1, 10.10.10.10, 4 vCPU, 8 Go, 80 Go
- [x] Wazuh 4.14.11 all-in-one installé (11 décembre, jalon du 12 décembre tenu)
- [ ] Connexion au dashboard https://10.10.10.10 depuis le PC hôte
- [ ] Désactiver le dépôt Wazuh pour éviter les mises à jour accidentelles
- [ ] Snapshot de la VM 110 après installation
- [ ] Changer le mot de passe admin du dashboard (affiché en partie lors de l'installation)
- [ ] Agents Wazuh sur les victimes, journaux d'OPNsense vers Wazuh
- [ ] Scénarios d'attaque et règles de détection (13 au 27 décembre)
- [ ] Partie LLM : VM dédiée dans la zone SOC (binôme)
- [ ] Documentation et démo (28 au 31 décembre)
