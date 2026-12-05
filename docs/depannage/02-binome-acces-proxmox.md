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

## Vérifications proposées

- Option « Use Tailscale subnets » du client Windows du binôme.
- Ping de 10.10.10.1 (OPNsense dans la zone SOC) depuis le PC du binôme.
- Journal du pare-feu en direct (Firewall, Log Files, Live View) filtré sur 100.94.194.4.

## Résultat

Accès rétabli le 5 décembre 2026 à 23 h 21 : le binôme se connecte à l'interface web de Proxmox. Cause exacte à préciser.
