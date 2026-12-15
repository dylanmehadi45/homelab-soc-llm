# Dépannage : disque du PC hôte plein pendant l'installation de Kali

Date : 15 décembre 2026

## Symptôme

Pendant l'installation des logiciels de Kali (VM 301), l'installation s'est arrêtée faute de place. Au redémarrage, la VM 301 reste bloquée sur « Booting from Hard Disk... » et les VM 100 (OPNsense), 110 (Wazuh) et 201 (ubuntu-victime) sont arrêtées.

## Cause

Le disque virtuel de la VM Proxmox (250 Go dans VMware) est en allocation dynamique : son fichier grossit sur le disque C: du PC hôte au fur et à mesure des écritures des VM. Le disque C: étant plein, les écritures ont échoué. L'installation de Kali s'est arrêtée avant l'installation de GRUB, d'où l'absence de chargeur d'amorçage.

## Correction

- Place libérée sur C: : 82,9 Go libres sur 930 Go (capture 06-kali/30).
- Réinstallation de Kali en démarrant sur l'ISO (ordre de démarrage : ide2 en premier).
- Redémarrage d'OPNsense, puis de Wazuh et d'ubuntu-victime, avec vérification de leur état.

## Prévention

- Garder au moins 50 Go libres sur C: : le fichier du disque de la VM Proxmox peut encore grossir jusqu'à 250 Go, et les index de Wazuh augmentent chaque jour.
- Surveiller l'espace libre avant toute installation lourde (VM Windows, VM LLM et modèles Ollama).
