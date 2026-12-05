# Dépannage : le binôme n'accède pas à Proxmox par Tailscale

Date : 5 décembre 2026

## Symptôme

Le binôme ne parvient pas à ouvrir https://192.168.5.10:8006 depuis son PC.

## Constats

| Vérification | Résultat |
|---|---|
| PC du binôme dans le réseau Tailscale | Oui, 100.94.194.4, en ligne (pairs d'OPNsense et console Tailscale) |
| Routes annoncées par OPNsense | 10.10.10.0/24 et 192.168.5.10/32 |
| Routes approuvées dans la console Tailscale | Oui |
| Règles TAILSCALE dans OPNsense | Binôme vers Proxmox (TCP 8006) et vers la zone SOC, journalisées |
| Route de retour sur Proxmox | 100.64.0.0/10 via 192.168.5.20 |

## Analyse en cours

Étapes suivantes : vérifier l'option « Use Tailscale subnets » du client Windows, tester la zone SOC (ping 10.10.10.1) depuis le PC du binôme, et observer le journal du pare-feu en direct pendant une tentative.
