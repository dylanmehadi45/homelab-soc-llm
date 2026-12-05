# Homelab SOC avec LLM intégré

Projet en binôme : construction d'un SOC (Security Operations Center) sur Proxmox VE avec Wazuh, et intégration d'un LLM local (Ollama) pour le triage et l'enrichissement des alertes.

- Partie SOC : infrastructure Proxmox, réseau segmenté, OPNsense, Wazuh, scénarios d'attaque, règles de détection.
- Partie LLM : Ollama, script d'intégration avec les alertes Wazuh, prompts de triage, d'enrichissement et de fiche d'incident.

Période : du 3 au 31 décembre 2026.

## Environnement

| Élément | Valeur |
|---|---|
| Machine hôte | AMD Ryzen 5 7500F (6 cœurs, 12 threads), 32 Go de RAM, SSD NVMe |
| Hyperviseur hôte | VMware Workstation Pro 26H1 (Windows 11) |
| Proxmox VE | 9.3.1 (ISO 9.3-1), dans une VM VMware avec virtualisation imbriquée |
| VM Proxmox | 8 vCPU, 20 Go de RAM, disque de 250 Go, réseau NAT |
| Adresse de Proxmox | 192.168.5.10/24, passerelle et DNS 192.168.5.2 (NAT VMware VMnet8) |

## Plan réseau

| Bridge | Zone | Sous-réseau | Rôle |
|---|---|---|---|
| vmbr0 | Administration et WAN | 192.168.5.0/24 | Accès à Proxmox, WAN d'OPNsense |
| vmbr1 | SOC | 10.10.10.0/24 | Wazuh, LLM |
| vmbr2 | Victimes | 10.10.20.0/24 | Ubuntu Server, Windows |
| vmbr3 | Attaquant | 10.10.30.0/24 | Kali Linux |

## Organisation du dépôt

```
docs/
  captures/
    00-planning/   Tableaux de suivi monday.com
    01-proxmox/    Installation de VMware et de Proxmox VE
    02-reseau/     Bridges et segmentation réseau
    03-opnsense/   Installation et configuration du pare-feu OPNsense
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
