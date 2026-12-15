# Captures d'écran

## 00-planning : tableaux de suivi (3 décembre 2026)

| Fichier | Contenu |
|---|---|
| 01-monday-choix-des-vues.png | Choix des vues monday.com (Kanban, Gantt) |
| 02-monday-liste-projets.png | Création du projet |
| 03-monday-liste-projets-2.png | Création du projet |
| 04-monday-tableau-initial.png | Premier tableau avec les trois blocs du projet |
| 05-monday-creation-tableau-ia.png | Création d'un tableau par l'assistant IA |
| 06-monday-tableau-soc.png | Tableau de suivi de la partie SOC |
| 07-monday-tableau-llm-mise-en-place.png | Tableau LLM : mise en place et prototype |
| 08-monday-tableau-llm-prototype.png | Tableau LLM : prototype complété |
| 09-monday-tableau-llm-integration.png | Tableau LLM : groupe intégration ajouté |

## 01-proxmox : installation de l'hyperviseur (5 décembre 2026)

| Fichier | Contenu |
|---|---|
| 01-machine-hote-ressources.png | Ressources de la machine hôte, virtualisation activée |
| 02-broadcom-telechargements.png | Portail Broadcom, recherche de Workstation Pro |
| 03-vmware-choix-version.png | Choix de VMware Workstation Pro 26H1 pour Windows |
| 04-vmware-systeme-invite.png | Choix du système invité |
| 05-vmware-disque-virtuel.png | Configuration du disque virtuel |
| 06-vmware-recapitulatif-initial.png | Récapitulatif avant personnalisation du matériel |
| 07-vmware-processeurs.png | Réglage des processeurs et de la virtualisation imbriquée |
| 08-vmware-recapitulatif-final.png | Récapitulatif final : 8 cœurs, 20 Go, 250 Go, NAT |
| 09-vmware-carte-reseau-nat.png | Carte réseau en NAT |
| 10-proxmox-installation-reseau.png | Configuration réseau de l'installateur Proxmox |
| 11-proxmox-installation-resume.png | Résumé de l'installation de Proxmox VE |
| 12-proxmox-console-premier-demarrage.png | Console après le premier démarrage |
| 13-proxmox-interface-web-connexion.png | Page de connexion de l'interface web |
| 14-proxmox-interface-web-datacenter.png | Interface web : vue Datacenter, Proxmox VE 9.3.1 |
| 15-proxmox-verification-virtualisation-imbriquee.png | Vérification de la virtualisation imbriquée : 8 cœurs avec l'extension svm |
| 16-proxmox-depots-tous-desactives.png | Dépôts APT : erreur, les dépôts Debian ont aussi été désactivés |
| 17-proxmox-depots-debian-reactives.png | Dépôts Debian réactivés, dépôts enterprise désactivés |
| 18-proxmox-depot-no-subscription-ajoute.png | Dépôt pve-no-subscription ajouté : configuration finale des dépôts |
| 19-proxmox-mise-a-jour-terminee.png | Mise à jour terminée, nouveau noyau 7.0.14-32 installé |
| 20-proxmox-mise-a-jour-console.png | Console de mise à jour : redémarrage demandé pour activer le noyau |
| 21-free-h-24-go.png | Après passage de la VM à 24 Go : free -h dans Proxmox, 23 Gi au total, 1,8 Gi utilisés (VM du lab pas encore relancées) |

## 02-reseau : bridges et segmentation (5 décembre 2026)

| Fichier | Contenu |
|---|---|
| 01-bridges-avant-creation.png | Seul vmbr0 existe avant la création des bridges du lab |
| 02-bridges-crees-non-appliques.png | vmbr1, vmbr2 et vmbr3 créés avec leurs commentaires, configuration pas encore appliquée |
| 03-bridges-actifs.png | Configuration appliquée : vmbr0 à vmbr3 présents, les bridges du lab sans VM sont en état UNKNOWN |

## 03-opnsense : pare-feu entre les zones (5 décembre 2026)

| Fichier | Contenu |
|---|---|
| 01-iso-opnsense-26-7.png | ISO d'OPNsense 26.7 (image dvd, amd64) téléchargée et décompressée |
| 02-upload-iso-proxmox.png | Envoi de l'ISO d'OPNsense dans le stockage local de Proxmox |
| 03-upload-iso-termine.png | ISO copiée dans /var/lib/vz/template/iso/ (TASK OK) |
| 04-creation-vm-disque-erreur.png | Création de la VM : 16 saisi dans le numéro de périphérique (scsi16) au lieu de la taille |
| 05-creation-vm-recapitulatif.png | Récapitulatif de la VM OPNsense : 2 cœurs, 2 Go, disque de 16 Go, carte réseau encore en e1000 |
| 06-vm-onglet-general.png | Création de la VM : VM ID 100, nom opnsense |
| 07-vm-onglet-os.png | ISO OPNsense 26.7, type de système Other |
| 08-vm-onglet-system.png | Paramètres système par défaut (SeaBIOS, i440fx) |
| 09-vm-onglet-disks.png | Disque corrigé : scsi0, 16 Go sur local-lvm |
| 10-vm-onglet-cpu.png | 1 socket, 2 cœurs |
| 11-vm-onglet-memory.png | 2048 Mo de RAM |
| 12-vm-onglet-network-e1000.png | Carte réseau sur vmbr0, modèle encore en Intel E1000 |
| 13-vm-onglet-confirm.png | Récapitulatif avant création |
| 14-vm-onglet-network-virtio.png | Carte réseau corrigée : modèle VirtIO sur vmbr0 |
| 15-vm-hardware-cartes-e1000.png | Onglet Hardware : quatre cartes réseau sur vmbr0 à vmbr3, net1 à net3 encore en e1000 |
| 16-edition-carte-net1.png | Édition de net1 : firewall décoché, modèle à passer de Intel E1000 à VirtIO |
| 17-vm-hardware-final.png | Matériel final : quatre cartes VirtIO sans pare-feu Proxmox, de vmbr0 à vmbr3 |
| 18-installateur-choix-clavier.png | Installateur OPNsense (bsdinstall) : choix du clavier |
| 19-installateur-menu-installation.png | Menu de l'installateur OPNsense 26.7 : choix entre ZFS et UFS |
| 20-installateur-choix-disque.png | Choix du disque d'installation : da0 (16 Go), pas le lecteur DVD cd0 |
| 21-installateur-progression.png | Copie du système sur le disque en cours (90 %) |
| 22-installateur-configuration-finale.png | Fin de l'installation : changement du mot de passe root puis Complete Install |
| 23-installateur-installation-terminee.png | Installation terminée : arrêt de la VM pour retirer l'ISO avant le premier démarrage |
| 24-premier-demarrage-chargeur.png | Premier démarrage d'OPNsense 26.7 depuis le disque |
| 25-menu-console-attribution-par-defaut.png | Menu console : attribution par défaut inversée (LAN sur vtnet0, WAN sur vtnet1), à corriger |
| 26-attribution-interfaces-mac.png | Attribution des interfaces : les MAC de vtnet0 à vtnet3 correspondent à net0 à net3, WAN sur vtnet0 |
| 27-attribution-interfaces-recapitulatif.png | Récapitulatif : WAN vtnet0, LAN vtnet1, OPT1 vtnet2, OPT2 vtnet3 |
| 28-configuration-ip-choix-interface.png | Option 2 du menu : choix de l'interface à configurer (WAN en DHCP par défaut) |
| 29-configuration-wan-dhcp.png | Configuration du WAN : refus du DHCP pour une IP fixe |
| 30-configuration-opt2-passerelle-erreur.png | Erreur : passerelle saisie sur OPT2 (interface interne), configuration annulée et refaite |
| 31-menu-interfaces-configurees.png | Zones internes configurées (10.10.10.1, 10.10.20.1, 10.10.30.1), WAN encore en DHCP (192.168.5.129) |
| 32-shell-pfctl-desactive.png | Désactivation temporaire du pare-feu (pfctl -d) pour accéder à l'interface web |
| 33-interface-web-delai-depasse.png | Premier essai d'accès à https://192.168.5.20 : délai dépassé |
| 34-configuration-wan-ip-fixe.png | Configuration du WAN en IP fixe 192.168.5.20 |
| 35-interfaces-finales-pf-desactive.png | Adressage final : WAN 192.168.5.20, LAN 10.10.10.1, OPT1 10.10.20.1, OPT2 10.10.30.1, pare-feu désactivé temporairement |
| 36-diagnostic-wan-internet-ok.png | Diagnostic : pare-feu désactivé, passerelle VMware et Internet (1.1.1.1) joignables depuis OPNsense |
| 37-diagnostic-proxmox-vers-wan-injoignable.png | Diagnostic : Proxmox ne joint pas 192.168.5.20 sur vmbr0 (Destination Host Unreachable, pas de réponse ARP) |
| 38-diagnostic-opnsense-vers-proxmox-ok.png | Diagnostic : OPNsense joint Proxmox (192.168.5.10) quand c'est lui qui initie l'échange |
| 39-diagnostic-arp-wan-encore-en-129.png | Cause trouvée : vtnet0 porte encore l'adresse DHCP 192.168.5.129, l'IP fixe .20 n'est pas appliquée |
| 40-wan-ip-fixe-appliquee.png | Après redémarrage : vtnet0 porte bien 192.168.5.20/24 |
| 41-pf-desactive-apres-redemarrage.png | Pare-feu de nouveau désactivé temporairement après le redémarrage |
| 42-interface-web-page-connexion.png | Interface web d'OPNsense accessible sur https://192.168.5.20 |
| 43-assistant-etape-wan.png | Assistant de configuration, étape WAN : passerelle à renseigner, blocage RFC1918 à décocher |
| 44-assistant-etape-lan.png | Assistant, étape LAN : 10.10.10.1/24 avec serveur DHCP |
| 45-assistant-options.png | Assistant, options : un seul WAN, enregistrement DHCP/DNS automatique, pas d'IPsec |
| 46-regle-wan-organisation.png | Création de la règle WAN : section Organisation |
| 47-regle-wan-destination.png | Règle WAN : destination This Firewall, port HTTPS (443) |
| 48-regle-wan-formulaire-haut.png | Règle WAN : interface WAN, Pass, In, IPv4, TCP |
| 49-regle-wan-formulaire-bas.png | Règle WAN : source 192.168.5.1/32, destination This Firewall, port 443 |
| 50-mise-a-jour-requise-plugin.png | Installation d'un plugin refusée : mise à jour vers 26.7.10p2 requise |
| 51-notes-version-26-7-10.png | Notes de version d'OPNsense 26.7.10 avant la mise à jour |
| 52-mise-a-jour-en-cours.png | Mise à jour d'OPNsense en cours (105 paquets) |
| 53-syslog-distant-vers-wazuh.png | Destination syslog distante : UDP(4), filter (filterlog), 10.10.10.10:514, RFC5424 décoché |

## 04-tailscale : accès à distance pour le binôme (5 décembre 2026)

| Fichier | Contenu |
|---|---|
| 01-opnsense-tailscale-authentification.png | Page d'authentification du plugin Tailscale (clé non visible) |
| 02-opnsense-routes-annoncees.png | Routes annoncées par OPNsense : zone SOC 10.10.10.0/24 et Proxmox 192.168.5.10/32 |
| 03-opnsense-tailscale-parametres.png | Paramètres du plugin : activé, port 41641, pas de nœud de sortie, pas d'acceptation de routes |
| 04-opnsense-attribution-interfaces.png | Page des attributions d'interfaces avant l'ajout de tailscale0 |
| 05-opnsense-ajout-interface-tailscale0.png | Ajout de l'interface tailscale0, sans adresse IPv4 et sans blocage des réseaux privés |
| 06-opnsense-interface-opt3-ajoutee.png | Interface opt3 (tailscale0) ajoutée, état encore inactif |
| 07-opnsense-interfaces-renommees.png | Interfaces renommées VICTIMES, ATTAQUANT et TAILSCALE |
| 08-opnsense-tailscale-statut-running.png | Statut du plugin : Running, adresse Tailscale d'OPNsense 100.122.71.6 |
| 09-proxmox-route-retour-tailscale.png | Proxmox : ajout de la route de retour 100.64.0.0/10 via OPNsense (192.168.5.20) |
| 10-proxmox-route-permanente.png | Route de retour rendue permanente dans /etc/network/interfaces et présente dans la table de routage |
| 11-regle-binome-proxmox-haut.png | Règle Binôme vers Proxmox : interface TAILSCALE, Pass, In, IPv4, TCP |
| 12-regle-binome-proxmox-bas.png | Règle Binôme vers Proxmox : source 100.64.0.0/10, destination 192.168.5.10/32 port 8006, journalisée |
| 13-erreur-interface-origin.png | Erreur de validation : le champ Interface (origin) ne doit pas être rempli sur une règle entrante |
| 14-regle-binome-soc-haut.png | Règle Binôme vers zone SOC : interface TAILSCALE, origine any, Pass, In, IPv4, tout protocole |
| 15-regle-binome-soc-bas.png | Règle Binôme vers zone SOC : source 100.64.0.0/10, destination SOC network |
| 16-liste-regles-pare-feu.png | Liste des règles : règles par défaut de SOC, accès admin WAN, deux règles TAILSCALE journalisées |
| 17-proxmox-droits-binome.png | Droits Proxmox du compte du binôme : pool-llm, stockage, et uniquement le bridge vmbr1 |
| 18-opnsense-tailscale-pair-binome.png | Le PC Windows du binôme apparaît comme pair Tailscale (100.94.194.4) |
| 19-console-tailscale-machines.png | Console Tailscale : opnsense et le PC du binôme (comptes masqués), routes annoncées en attente d'approbation |
| 20-console-tailscale-routes-approuvees.png | Routes 10.10.10.0/24 et 192.168.5.10/32 approuvées dans la console Tailscale |

## 05-ubuntu-victime : victime Linux (6 décembre 2026)

| Fichier | Contenu |
|---|---|
| 01-alias-rfc1918.png | Alias RFC1918 : 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |
| 02-regles-avant-zone-victimes.png | Liste des règles avant l'ouverture de la zone Victimes : aucune règle VICTIMES |
| 03-regle-dns-victimes.png | Règle DNS des victimes : TCP/UDP de VICTIMES network vers This Firewall, port 53, journalisée |
| 04-regles-zone-victimes.png | Règles VICTIMES : DNS vers OPNsense et accès à Internet uniquement (! RFC1918) |
| 05-regles-victimes-description.png | Description ajoutée à la règle DNS des victimes |
| 06-somme-sha256-iso-ubuntu.png | Somme SHA256 de l'ISO ubuntu-26.04.1-live-server-amd64.iso |
| 07-creation-vm-iso-absente.png | Création de la VM : l'ISO d'Ubuntu n'est pas encore dans le stockage local |
| 08-vm-onglet-system.png | Onglet System : contrôleur VirtIO SCSI single, agent QEMU à cocher |
| 09-vm-onglet-disks.png | Onglet Disks : scsi0 de 30 Go sur local-lvm, IO thread activé |
| 10-vm-hardware-initial.png | VM 201 créée : 2 Go, 2 cœurs, disque de 30 Go, carte sur vmbr2 (pare-feu Proxmox et Discard à corriger) |
| 11-vm-hardware-corrige.png | Matériel corrigé : Discard activé, carte réseau sans pare-feu Proxmox |
| 12-vm-options-agent-qemu.png | Options de la VM : agent QEMU activé, virtualisation KVM active |
| 13-installateur-type-installation.png | Installateur Ubuntu : installation Ubuntu Server standard, sans pilotes tiers |
| 14-installateur-reseau-dhcp-echec.png | Configuration réseau : échec de l'autoconfiguration DHCP sur ens18, passage en IP fixe |
| 15-installateur-menu-ens18.png | Menu de l'interface ens18 : Edit IPv4 |
| 16-installateur-ipv4-manuel.png | Formulaire IPv4 en mode manuel |
| 17-installateur-ipv4-rempli.png | IP fixe 10.10.20.10/24, passerelle et DNS 10.10.20.1 (OPNsense) |
| 18-installateur-reseau-statique.png | ens18 configurée en statique 10.10.20.10/24 |
| 19-installateur-miroir-joignable.png | Test du miroir réussi (archive.ubuntu.com atteint) : DNS et accès Internet de la zone Victimes validés |
| 20-installateur-stockage.png | Stockage : disque entier de 30 Go en LVM, sans chiffrement LUKS |
| 21-installateur-resume-stockage.png | Résumé du stockage : / de 14 Go sur LVM, 14 Go libres dans le groupe ubuntu-vg, /boot de 2 Go |
| 22-installateur-menu-point-montage.png | Menu du point de montage / : seule l'option Démonter, la taille se modifie sur le volume logique |
| 23-installateur-agrandissement-lv.png | Volume logique ubuntu-lv agrandi à 27,996 Go (ext4, monté sur /) |
| 24-installateur-stockage-final.png | Stockage final : / de 28 Go en LVM, /boot de 2 Go, plus d'espace libre |
| 25-installateur-profil.png | Profil : serveur ubuntu-victime, utilisateur adminlab (mot de passe masqué) |
| 26-installateur-ubuntu-pro.png | Ubuntu Pro non activé (Skip for now) |
| 27-installateur-ssh.png | Configuration SSH : serveur OpenSSH à installer, authentification par mot de passe conservée pour le scénario de bruteforce |
| 28-installateur-snaps.png | Aucun snap supplémentaire installé |
| 29-verification-ip-ping-passerelle.png | ens18 en 10.10.20.10/24 ; le ping vers OPNsense (10.10.20.1) est bloqué car aucune règle n'autorise l'ICMP vers le pare-feu |
| 30-verification-dns-ssh.png | DNS fonctionnel (ubuntu.com résolu), ping de ubuntu.com sans réponse, serveur SSH actif sur le port 22 |
| 31-mise-a-jour-agent-qemu.png | Mise à jour du système et installation de qemu-guest-agent ; erreur de frappe tty50 au lieu de ttyS0 pour la console série |
| 32-ajout-port-serie.png | Port série serial0 ajouté (en orange : appliqué au prochain démarrage) pour la console xterm.js |
| 33-correction-serial-getty.png | Correction : désactivation de tty50, activation de serial-getty@ttyS0 |
| 34-vm-redemarree-iso-retiree.png | ISO retirée, port série actif, VM arrêtée puis redémarrée |
| 35-console-xterm-hostnamectl.png | Console xterm.js avec copier-coller : ubuntu-victime, Ubuntu 26.04.1 LTS, noyau 7.0.0-44, virtualisation KVM |
| 36-snapshot-base-propre.png | Snapshot base_propre de la VM 201, avec l'état de la mémoire |
| 37-redemarrage-apres-incident-disque.png | ubuntu-victime redémarrée après l'incident disque du 15 décembre : invite de connexion sur la console série |
| 38-ejection-iso-vm-201.png | Éjection de l'ISO Ubuntu sur la VM 201 (disque 30 Go, vmbr2) : Do not use any media |

## 06-kali : machine attaquante (6 décembre 2026)

| Fichier | Contenu |
|---|---|
| 01-iso-kali-proxmox.png | ISO kali-linux-2026.3-installer-amd64 envoyée dans Proxmox |
| 02-regle-dns-attaquant-haut.png | Règle DNS de l'attaquant : interface ATTAQUANT, Pass, In, IPv4, TCP/UDP |
| 03-regle-dns-attaquant-bas.png | Règle DNS de l'attaquant : ATTAQUANT network vers This Firewall, port 53 |
| 04-regle-attaquant-vers-victimes.png | Règle Attaquant vers zone Victimes : tout protocole, journalisée |
| 05-regle-attaquant-victimes-haut.png | Règle Attaquant vers zone Victimes : description et interface ATTAQUANT |
| 06-regle-attaquant-victimes-bas.png | Règle Attaquant vers zone Victimes : formulaire complet avant enregistrement |
| 07-regle-attaquant-internet-haut.png | Règle Attaquant vers Internet uniquement : interface ATTAQUANT, tout protocole |
| 08-regle-attaquant-internet-sans-inversion.png | Erreur évitée : Invert Destination non coché, la règle aurait autorisé l'attaquant vers tous les réseaux privés, dont le SOC |
| 09-regle-attaquant-internet-corrigee.png | Règle corrigée : Invert Destination coché, destination RFC1918, donc Internet uniquement |
| 10-liste-regles-attaquant.png | Règles ATTAQUANT : DNS vers OPNsense, vers la zone Victimes, et Internet uniquement (! RFC1918) |
| 11-bridges-proxmox-actifs.png | Bridges Proxmox : vmbr1 SOC, vmbr2 Victimes, vmbr3 Attaquant, tous actifs |
| 12-vm-kali-hardware-initial.png | VM 301 kali-attaquant créée : 4 Go, 2 cœurs, 40 Go, vmbr3 (pare-feu Proxmox et Discard à corriger) |
| 13-vm-kali-options.png | Options de la VM 301 : agent QEMU activé, KVM actif, démarrage sur le disque puis l'ISO |
| 14-installateur-texte-langues.png | Installateur Kali en mode texte : liste des langues (suite de la liste) |
| 15-recreation-vm-301-id-deja-pris.png | Tentative de recréer la VM 301 : ID déjà utilisé (champ rouge) et pool-llm sélectionné par erreur ; annulé, la VM existante est réutilisée |
| 16-disque-discard-coche.png | Disque scsi0 de la VM 301 : Discard et IO thread cochés, réseau sur vmbr3 |
| 17-installateur-texte-liste-langues-31-75.png | Installateur Kali en mode texte (console xterm.js) : langues 31 à 75, French en 24 hors écran |
| 18-dhcp-echoue-zone-attaquant.png | Installateur Kali : clavier 30 (français), interface ens18 détectée, échec de la configuration DHCP dans la zone Attaquant |
| 19-config-manuelle-ip-10-10-30-10.png | Configuration réseau manuelle (choix 3) : adresse 10.10.30.10/24, passerelle proposée 10.10.30.1 |
| 20-passerelle-dns-hostname.png | Passerelle et DNS 10.10.30.1, demande du nom de machine (recadrée) |
| 21-identifiant-attaquanty-faute.png | Identifiant saisi avec une faute de frappe : attaquanty (conservé) |
| 22-mot-de-passe-et-demarrage-partitionnement.png | Mot de passe saisi (masqué), horloge, démarrage de l'outil de partitionnement (recadrée) |
| 23-partitionnement-disque-entier-sda.png | Partitionnement assisté sur un disque entier, disque sda 42,9 Go QEMU HARDDISK (recadrée, conversation tierce retirée) |
| 24-schema-une-seule-partition.png | Schéma de partitionnement : tout dans une seule partition (choix 1) |
| 25-table-partitions-ext4-swap.png | Table des partitions proposée : / en ext4 (40,7 Go) et swap (2,2 Go) |
| 26-confirmation-ecriture-disque.png | Confirmation de l'écriture des partitions sur sda (défaut Non, répondre 1 : Oui) |
| 27-selection-logiciels-defaut.png | Sélection des logiciels par défaut : Xfce, top10, outils par défaut (1 2 5 6 7) |
| 28-boot-disque-bloque-apres-echec-install.png | Après l'échec de l'installation (disque du PC hôte plein) : la VM reste bloquée sur « Booting from Hard Disk... », aucun chargeur d'amorçage installé |
| 29-hardware-vm-301-autres-vm-arretees.png | Matériel de la VM 301 (ISO Kali 2026.3 en ide2, disque 40 Go discard, vmbr3) ; seule la VM 301 est démarrée, les VM 100, 110 et 201 sont arrêtées |
| 30-espace-libre-c-apres-nettoyage.png | Disque C: du PC hôte après nettoyage : 82,9 Go libres sur 930 Go |
| 31-boot-order-avant-modification.png | Ordre de démarrage de la VM 301 avant modification : scsi0, ide2, net0 |
| 32-graphical-install-schema-partition.png | Réinstallation en Graphical install : schéma « Tout dans une seule partition » sur sda 42,9 Go |
| 33-graphical-table-partitions.png | Table des partitions en mode graphique : / ext4 40,7 Go et swap 2,2 Go, « Terminer le partitionnement » sélectionné |
| 34-graphical-terminer-partitionnement-bouton-continuer.png | Même écran avec le bouton Continuer visible |
| 35-graphical-confirmation-ecriture-disque.png | Confirmation de l'écriture sur sda (ext4 et swap), Non coché par défaut |
| 36-graphical-selection-logiciels.png | Sélection des logiciels (mode graphique) : Xfce, top10, outils par défaut |
| 37-graphical-grub-oui.png | Installation des logiciels terminée sans erreur ; GRUB sur le disque principal : Oui |
| 38-graphical-grub-peripherique.png | Choix du périphérique pour GRUB : « Choix manuel » sélectionné par défaut, à remplacer par /dev/sda |
| 39-redemarrage-sur-iso-apres-install.png | Fin de l'installation : la VM a redémarré sur l'ISO (ide2 encore en premier dans l'ordre de démarrage) |
| 40-shutdown-echoue-menu-iso.png | Trois Shutdown de la VM 301 en échec (le menu de l'ISO ignore l'arrêt ACPI, puis verrou) : utiliser Stop |
| 41-bureau-kali-installe.png | Kali 2026.3 installé : bureau Xfce après démarrage sur le disque |
| 42-ip-et-nc-victime-timeout.png | Kali : eth0 en 10.10.30.10/24, utilisateur attaquant, machine kali-attaquante ; nc vers 10.10.20.10:22 en délai dépassé (victime ou OPNsense arrêtés après l'incident disque) |
| 43-segmentation-victime-ouverte-soc-bloque.png | Test de segmentation depuis Kali : 10.10.20.10:22 ouvert, 10.10.10.10:443 en délai dépassé alors que la VM Wazuh tourne : blocage par OPNsense confirmé |
| 44-hostnamectl-kali.png | hostnamectl : kali-attaquante, Kali Rolling, noyau 7.1.5, KVM ; hostname -i = 10.10.30.10 |
| 45-ejection-iso-kali.png | Éjection de l'ISO Kali 2026.3 sur la VM 301 : Do not use any media |
| 46-scenario1-nmap-soc-200-ports-filtres.png | Scénario 1 : nmap -Pn -sS -p 1-200 10.10.10.10 depuis Kali, 200 ports filtrés (aucune réponse), 41,6 s, fin vers 20:29 |

## 07-wazuh : SIEM de la zone SOC (11 décembre 2026)

| Fichier | Contenu |
|---|---|
| 01-creation-vm-wazuh-recapitulatif.png | VM 110 Wazuh : 4 vCPU, 8 Go, 80 Go avec Discard, vmbr1 sans pare-feu Proxmox, agent QEMU |
| 02-console-serie-vide-pendant-installation.png | Console xterm.js vide pendant l'installation : l'installateur s'affiche sur la console graphique (noVNC) |
| 03-installateur-type-installation.png | Installateur Ubuntu de la VM Wazuh : Ubuntu Server standard |
| 04-installateur-ipv4-manuel.png | IP fixe 10.10.10.10/24 (le DHCP de la zone SOC avait attribué 10.10.10.166) |
| 05-installateur-reseau-statique.png | ens18 configurée en statique 10.10.10.10/24 |
| 06-installateur-miroir-ok.png | Test du miroir réussi depuis la zone SOC (« This mirror location passed tests ») |
| 07-installateur-stockage.png | Stockage : disque entier de 80 Go en LVM, sans chiffrement |
| 08-installateur-stockage-final.png | Stockage final : / de 78 Go en LVM, /boot de 2 Go |
| 09-installateur-profil-vide.png | Écran du profil avant saisie |
| 10-installation-en-cours.png | Installation d'Ubuntu en cours sur la VM Wazuh |
| 11-mise-a-jour-console-serie.png | Système mis à jour, console série serial-getty@ttyS0 activée |
| 12-console-xterm-installation-agent.png | Connexion par xterm.js (Ubuntu 26.04.1, IP 10.10.10.10, / de 76 Go), installation de l'agent QEMU puis lancement de l'assistant Wazuh |
| 13-assistant-wazuh-demarrage.png | Assistant d'installation Wazuh 4.14.11 : vérification matérielle passée, certificats générés, installation de l'indexer |
| 14-route-windows-vers-zone-soc.png | Route permanente sur le PC hôte : 10.10.10.0/24 via OPNsense (192.168.5.20) |
| 15-regle-wan-dashboard-wazuh.png | Règle WAN : PC hôte (192.168.5.1) vers le dashboard Wazuh (10.10.10.10) en HTTPS, journalisée |
| 16-assistant-wazuh-indexer-manager-filebeat.png | Indexer, manager et Filebeat installés et démarrés ; installation du dashboard en cours |
| 17-installation-wazuh-terminee.png | Installation de Wazuh terminée : dashboard démarré sur le port 443 (identifiants masqués) |
| 18-depot-wazuh-desactive.png | Dépôt Wazuh désactivé : apt update ne contacte plus que les dépôts Ubuntu |
| 19-verification-depot-commente.png | Vérification : la ligne du dépôt Wazuh commence par #deb (désactivée) |
| 20-deploiement-agent-ubuntu.png | Assistant de déploiement d'agent : DEB amd64, serveur 10.10.10.10, agent ubuntu-victime |
| 21-installation-agent-ubuntu-victime.png | Agent Wazuh 4.14.11 téléchargé et installé sur ubuntu-victime (10.10.20.10) |
| 22-demarrage-agent-ubuntu-victime.png | Service wazuh-agent activé et démarré sur ubuntu-victime |
| 23-agent-ubuntu-active-running.png | Service wazuh-agent actif (active (running)) sur ubuntu-victime |
| 24-journal-agent-modules-demarres.png | Journal de l'agent : modules FIM, logcollector, SCA et syscollector démarrés ; pas de politique SCA CIS pour Ubuntu 26.04 |
| 25-journal-agentd-demande-cle.png | wazuh-agentd démarré, version détectée (Ubuntu 26.04.1, Wazuh 4.14.11), demande de clé envoyée à 10.10.10.10 |
| 26-erreur-enrolement-1515.png | Erreur 1208 : l'agent ne joint pas le service d'enrôlement 10.10.10.10:1515 |
| 27-diagnostic-ports-manager-et-nc.png | Diagnostic : le manager écoute sur 1514 et 1515, mais la victime obtient un délai dépassé vers 1515 (blocage réseau) |
| 28-nc-1515-timeout-depuis-victime.png | Nouveau test nc vers 10.10.10.10:1515 depuis la victime : délai dépassé |
| 29-regles-opnsense-regle-agents-absente.png | Liste des règles OPNsense : aucune règle VICTIMES vers 10.10.10.10 TCP 1514-1515 (cause du blocage) |
| 30-creation-regle-agents-port-mal-saisi.png | Formulaire de la règle « Agents des victimes vers Wazuh » : champ port saisi en texte libre et description vide, corrigés avant Save |
| 31-nc-1515-succeeded.png | Après création de la règle : la victime joint 10.10.10.10:1515 (succeeded) |
| 32-agent-cle-recue-et-connecte.png | Agent ubuntu-victime : « Valid key received » puis « Connected to the server ([10.10.10.10]:1514/tcp) » |
| 33-dashboard-agent-ubuntu-victime-active.png | Dashboard Wazuh, Endpoints : agent 001 ubuntu-victime, 10.10.20.10, Ubuntu 26.04.1, v4.14.11, Active |
| 34-test-alerte-sudo-3-echecs.png | Test de détection : trois échecs sudo sur ubuntu-victime (« maximum 3 incorrect authentication attempts ») |
| 35-threat-hunting-premieres-alertes.png | Threat Hunting : 182 alertes, 4 échecs d'authentification, agents wazuh et ubuntu-victime, techniques ATT&CK Password Guessing et Sudo and Sudo Caching |
| 36-role-soc-lecture-seule-tenant-rw.png | Rôle indexer soc_lecture_seule créé (cluster_composite_ops_ro, read sur *) ; tenant global_tenant resté en Read and Write, à corriger en Read only |
| 37-role-soc-lecture-seule-tenant-ro.png | Rôle soc_lecture_seule corrigé : tenant global_tenant en Read only |
| 38-role-mapped-user-binome-llm.png | Compte binome-llm associé au rôle indexer soc_lecture_seule |
| 39-mapping-serveur-utilisateur-non-valide.png | Roles mapping côté serveur Wazuh : binome-llm saisi mais non sélectionné (champ souligné en rouge) |
| 40-mapping-serveur-liste-sans-binome.png | Liste des utilisateurs internes proposée par le mapping serveur : binome-llm absent |
| 41-mapping-serveur-binome-llm-readonly.png | Roles mapping côté serveur Wazuh : binome-llm associé au rôle readonly (avant enregistrement) |
| 42-run-as-true-wazuh-yml.png | wazuh.yml du dashboard : run_as: true actif (les deux autres lignes sont des exemples commentés) |
| 43-connexion-binome-llm-reussie.png | Connexion au dashboard avec le compte binome-llm : alertes visibles, 1 agent actif |
| 44-indexer-9200-local-uniquement.png | L'API de l'indexer (port 9200) n'écoute que sur 127.0.0.1 : inaccessible depuis la VM LLM |
| 45-ossec-conf-bloc-syslog-514.png | ossec.conf : bloc remote syslog UDP 514 ajouté, réservé à OPNsense (10.10.10.1), écoute sur 10.10.10.10 |
| 46-remoted-ecoute-udp-514.png | Après redémarrage du manager : wazuh-remoted écoute en UDP sur 10.10.10.10:514 |
| 47-tcpdump-syslog-opnsense-recu.png | tcpdump sur Wazuh : syslog reçu de 10.10.10.1 (local0.info, filterlog, format CSV pf, blocages côté WAN) pendant le test nc depuis Kali |
| 48-aucune-alerte-srcip-kali.png | Threat Hunting, data.srcip: 10.10.30.10 sur 24 h : aucun résultat (décodage ou niveau de règle à vérifier) |
| 49-lignes-filterlog-kali-bloque.png | Lignes filterlog de Kali : DNS autorisé (règle 83) et SYN vers 10.10.10.10:443 bloqués par la règle par défaut (8) sur vtnet3 |
| 50-logtest-filterlog-pf-87701.png | wazuh-logtest sur une ligne filterlog de Kali : décodeur pf, srcip 10.10.30.10, dstip 10.10.10.10:443, règle 87701 niveau 5 |
| 51-alertes-87702-scan.png | Threat Hunting, rule.id: 87702 : 3 alertes de niveau 10 (vers 20:20, 20:25 et 20:29), MITRE Brute Force, sources à identifier |
| 52-events-87702-toutes-les-4-minutes.png | Events 87702 : 20:20:55, 20:25:05, 20:29:06, soit une alerte toutes les 4 minutes environ (délai ignore=240 de la règle) |
| 53-events-87702-srcip.png | Sources des alertes 87702 : 176.58.90.207 à 20:20:55 et 20:25:05 (bruit WAN), 10.10.30.10 à 20:29:06 (scan nmap de Kali) |
| 54-local-rules-regle-100100.png | local_rules.xml : règle 100100 ajoutée après le groupe d'exemple (100001) |
| 55-alerte-100100-t1046.png | Après relance du scan : alerte personnalisée 100100, niveau 10, MITRE Network Service Discovery (T1046) |
| 56-event-100100-srcip-kali.png | Événement 100100 à 20:36:43 : description dynamique avec l'IP source, data.srcip 10.10.30.10, un seul hit (aucun faux positif WAN) |
| 57-regle-100101-hors-groupe.png | Règle 100101 collée après la balise </group> : hors de tout groupe, à corriger avant redémarrage |
| 58-regle-100101-corrigee.png | Règle 100101 replacée dans le groupe local,opnsense (</group> en fin de fichier) |
| 59-manager-redemarre-regles-100100-100101.png | wazuh-manager redémarré avec les règles 100100 et 100101 : active (running) |
| 60-regle-100102-ajoutee.png | Règle 100102 ajoutée sous la 100101, dans le groupe |
| 61-logtest-regle-100103.png | wazuh-logtest sur la ligne sudo réelle : décodeur sudo (srcuser stagiaire, command find -exec), règle 100103 niveau 12, T1548.003 et T1059.004 |

## 08-scenarios

| Fichier | Contenu |
|---|---|
| 01-hydra-erreur-syntaxe-url.png | Scénario 2 : liste de 50 mots de passe prête ; hydra en erreur (Unknown service) : option -P oubliée devant mdp.txt |
| 02-hydra-option-P-manquante.png | Nouvelles erreurs hydra : sans -P, mdp.txt est pris pour la cible et l'IP pour le service |
| 03-hydra-attaque-lancee.png | Scénario 2 lancé : hydra, 4 tâches, 50 essais sur adminlab vers ssh://10.10.20.10:22 |
| 04-recherche-auth-failed-vide.png | Recherche agent.name: ubuntu-victime and rule.groups: authentication_failed juste après le lancement : aucun résultat, avertissement de syntaxe |
| 05-hydra-timeout-port-22.png | hydra : « could not connect to ssh://10.10.20.10:22 - Timeout », cause : VM 201 ubuntu-victime éteinte |
| 06-dashboard-victime-apres-hydra.png | Après le bruteforce : 45 alertes sur ubuntu-victime, 20 échecs d'authentification, niveaux 3, 5 et 7 seulement, MITRE Password Guessing, SSH, Valid Accounts, Remote Services |
| 07-dashboard-victime-niveau-10-brute-force.png | Quelques secondes plus tard : 53 alertes, 23 échecs, apparition du niveau 10 et de la technique Brute Force (barre des tâches retirée) |
| 08-events-bruteforce-succes-5715.png | Détail des alertes : 5760 (échecs, niveau 5), 5763 et 2502 (bruteforce, niveau 10) depuis 10.10.30.10, puis 5715 « sshd: authentication success » depuis 10.10.30.10 à 20:47:19 : hydra a trouvé le mot de passe ; aucune alerte de corrélation échecs puis succès |
| 09-deuxieme-hydra-pas-de-niveau-12.png | Deuxième bruteforce (20:53) : 87 alertes, 49 échecs, 6 succès, mais aucune alerte de niveau 12 ou plus : la règle 100101 ne s'est pas déclenchée |
| 10-succes-avant-echecs.png | Ordre des événements du deuxième bruteforce : succès 5715 à 20:53:26.0, avant les échecs 5760 et l'alerte 5763 (20:53:26.1 et après) : la corrélation « échecs puis succès » ne peut pas se déclencher |
| 11-regle-100102-niveau-13.png | Troisième bruteforce : 1 alerte de niveau 12 ou plus, niveau 13 présent : la règle 100102 détecte la compromission (barre des tâches retirée) |
| 12-event-100102-compte-adminlab.png | Événement 100102 à 20:56:22 : « Connexion SSH réussie depuis la zone Attaquant (10.10.30.10) : compte adminlab... », niveau 13, entouré des échecs 5760 et de l'alerte 5763 |
| 13-preparation-stagiaire-sudoers-find.png | Scénario 3, préparation : compte stagiaire créé, erreur de configuration « stagiaire ALL=(root) NOPASSWD: /usr/bin/find » dans /etc/sudoers.d/stagiaire, visudo -c : parsed OK |
| 14-ssh-stagiaire-depuis-kali.png | Scénario 3 : connexion SSH de Kali sur ubuntu-victime avec le compte stagiaire |
| 15-id-et-sudo-l-stagiaire.png | Reconnaissance des droits : stagiaire (uid 1001, sans groupe sudo) peut lancer /usr/bin/find en root sans mot de passe |
| 16-find-sans-exec.png | Première tentative sans l'option -exec : find ne lance rien, pas de shell root |
| 17-shell-root-via-find-exec.png | Exploitation : après une tentative mal ordonnée (-exec . /bin/sh), sudo find . -exec /bin/sh \; -quit ouvre un shell root (invite #) |
| 18-id-root-uid-0.png | Dans le shell obtenu : id renvoie uid=0(root) gid=0(root) ; les ^[ viennent des flèches du clavier, non gérées par /bin/sh |
| 19-lecture-etc-shadow-root.png | En root : lecture de /etc/shadow (fichier réservé à root) ; les 3 premiers comptes n'ont pas d'empreinte (*), aucun secret exposé |
| 20-dashboard-stagiaire-niveau-max-4.png | Recherche data.srcuser:stagiaire : 8 alertes, niveau maximal 4, MITRE Valid Accounts et Sudo and Sudo Caching, aucune alerte de niveau 12 |
| 21-events-stagiaire-sudo-5402-5403.png | Détail : 5403 « First time user executed sudo » (niveau 4) à 21:05:30, puis 5402 « Successful sudo to ROOT executed » (niveau 3) à 21:05:48 et 21:06:00 : l'élévation de privilèges passe pour une action banale |
| 22-full-log-tape-dans-recherche.png | full_log tapé dans la barre de recherche principale au lieu de la liste des champs : aucun résultat |
| 23-rejeu-elevation-root.png | Rejeu de l'attaque après activation de la règle 100103 : SSH stagiaire depuis 10.10.30.10, sudo find -exec, uid=0(root) |
| 24-chaine-100102-100103.png | Chaîne complète : 100102 (connexion SSH depuis 10.10.30.10, niveau 13) puis 100103 (find -exec en root, niveau 12) ; srcip vide sur 100103 |

## 09-windows

| Fichier | Contenu |
|---|---|
| 01-creation-vm-onglet-os.png | Création de la VM Windows : ISO Windows 11 (build 26300) sélectionnée, type d'OS encore sur Linux |
| 02-onglet-os-windows-virtio.png | Onglet OS corrigé : Microsoft Windows 11/2022/2025, lecteur supplémentaire virtio-win-0.1.302.iso |
| 03-onglet-system-par-defaut.png | Onglet System non prérempli : i440fx, SeaBIOS, TPM décoché (à passer en q35, OVMF, EFI et TPM v2.0) |
| 04-onglet-disks-par-defaut.png | Onglet Disks par défaut : 32 Go, Discard décoché (à passer en 64 Go, Discard et SSD emulation) |
| 05-onglet-confirm.png | Récapitulatif : OVMF, EFI avec clés préenregistrées, q35, 2 cœurs, 4096 Mo, ISO Windows 11 Enterprise 26H2 en ide2, VirtIO 0.1.302 en ide0, virtio sur vmbr2, ostype win11 |
| 06-onglet-confirm-suite.png | Suite du récapitulatif : scsi0 64 Go discard, ssd, iothread ; tpmstate0 v2.0 ; net0 sans pare-feu ; VM 202 |
