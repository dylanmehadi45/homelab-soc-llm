# Checklist du projet

Mise à jour : 15 décembre 2026, 21 h 50. Avancement de la partie SOC estimé à 72 % pour 45 % du temps écoulé.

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
- [x] Règle agents des victimes vers Wazuh (TCP 1514-1515)
- [x] Attaquant bloqué vers le SOC : nc vers 10.10.10.10:443 en délai dépassé depuis Kali, victime joignable en SSH (15 déc.)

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

### Finir Wazuh (11 au 12 décembre)
- [x] VM 110 Wazuh : Ubuntu 26.04.1, 10.10.10.10, 4 vCPU, 8 Go, 80 Go
- [x] Wazuh 4.14.11 all-in-one installé le 11 décembre (jalon du 12 décembre tenu)
- [x] Route Windows et règle WAN pour accéder au dashboard depuis le PC hôte
- [x] Mot de passe admin changé avec wazuh-passwords-tool.sh (compte réservé, non modifiable depuis l'interface)
- [ ] Choisir un mot de passe admin plus robuste (le premier choisi est trop courant)
- [x] Connexion au dashboard https://10.10.10.10 depuis le PC hôte (en navigation privée, cookie de l'ancienne session à supprimer)
- [x] Dépôt Wazuh désactivé (mises à jour accidentelles évitées)
- [x] Snapshot wazuh_installe de la VM 110
- [x] Compte Wazuh binome-llm en lecture seule, connexion au dashboard testée
- [ ] Accès du script du binôme aux alertes : API indexer en local uniquement (127.0.0.1:9200) ; choisir avec le binôme entre intégration Wazuh (proposée) et ouverture de l'API (question envoyée le 11 déc., sans réponse au 15 déc.)
- [x] Règle VICTIMES vers Wazuh : TCP 1514 et 1515 vers 10.10.10.10, journalisée (recréée le 11 déc., testée avec nc)
- [x] Agent Wazuh sur ubuntu-victime (connecté le 11 déc.)
- [x] Test de détection : échecs sudo visibles dans Threat Hunting avec mapping ATT&CK
- [x] Snapshots agent_connecte (VM 201) et compte_binome (VM 110)
- [x] Journaux du pare-feu OPNsense envoyés à Wazuh (syslog UDP 514, filterlog), réception vérifiée avec tcpdump
- [x] Décodage des journaux OPNsense vérifié (wazuh-logtest, décodeur pf) et alerte 87702 sur rafale de blocages
- [ ] Restreindre les règles par défaut de la zone SOC

### Machines restantes (12 au 13 décembre)
- [x] Discard coché sur le disque de Kali (VM 301)
- [x] Installer Kali 2026.3 (Xfce, 10.10.30.10, utilisateur attaquant, nom de machine kali-attaquante)
- [x] Kali : apt update et agent QEMU installés
- [x] ISO éjectées des VM 201 et 301, Kali redémarré
- [x] Snapshot kali_base
- [x] VM 202 windows-victime créée : Windows 11 Enterprise 26H2 (évaluation 90 jours), q35, UEFI, Secure Boot, TPM 2.0, 2 cœurs, 4 Go, 64 Go, vmbr2, pilotes VirtIO
- [ ] Installer Windows (10.10.20.20), Sysmon, agent Wazuh, snapshot

### Scénarios d'attaque (13 au 20 décembre)
- [x] Reconnaissance réseau depuis Kali (15 déc., docs/scenarios/01-reconnaissance-reseau.md)
- [x] Bruteforce SSH sur ubuntu-victime (15 déc., docs/scenarios/02-bruteforce-ssh.md)
- [x] Élévation de privilèges par abus de sudo find (15 déc., docs/scenarios/03-elevation-privileges-sudo.md)
- [ ] Persistance (Atomic Red Team)
- [ ] Mouvement latéral simple
- [ ] Transmettre les alertes réelles au binôme

### Détection (21 au 27 décembre)
- [x] Règle 100100 : scan depuis la zone Attaquant (T1046)
- [x] Règles 100101 et 100102 : compromission SSH depuis la zone Attaquant (T1110.001, T1078, T1021.004)
- [x] Règle 100103 : élévation de privilèges par sudo find -exec (T1548.003, T1059.004)
- [x] Snapshots regles_100100_100103 (VM 110) et apres_scenario3 (VM 201)
- [ ] Autres règles et décodeurs personnalisés
- [ ] Matrice de détection MITRE ATT&CK
- [ ] Tests de bout en bout avec la partie LLM

### Documentation et démo (28 au 31 décembre)
- [ ] Schéma d'architecture et plan d'adressage
- [ ] Procédures d'installation
- [ ] Fiches d'incident des scénarios
- [ ] Démo complète SOC et LLM

### Points en suspens
- [ ] Espace disque du PC hôte : garder au moins 50 Go libres sur C: (incident du 15 déc., voir docs/depannage/04) ; 108 Go libres le 15 déc. au soir après nettoyage
- [x] Budget mémoire : VM Proxmox passée de 20 à 24 Go le 15 déc. (OPNsense 2, Wazuh 8, Ubuntu 2, Kali 4, Windows 4 prévus ; la VM LLM imposera de ne pas tout allumer en même temps)
- [ ] SCA : pas de politique CIS pour Ubuntu 26.04 dans Wazuh 4.14 (la politique 22.04 est ignorée), à mentionner dans le rapport comme limite
- [ ] Échec du DHCP dans les zones Victimes et Attaquant (fonctionne dans la zone SOC) : vérifier les interfaces activées dans le service DHCP d'OPNsense ; contourné par des IP fixes
- [ ] Cause du blocage d'accès du binôme (journal de dépannage)
- [ ] Optionnel : règle ICMP des victimes vers OPNsense
