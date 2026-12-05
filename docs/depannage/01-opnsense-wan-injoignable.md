# Dépannage : interface web d'OPNsense injoignable sur le WAN

Date : 5 décembre 2026

## Symptôme

- `https://192.168.5.20` depuis Windows : délai dépassé (ERR_CONNECTION_TIMED_OUT).
- Le filtrage d'OPNsense est désactivé (`pfctl -s info` : Status Disabled).

## Constats

| Test | Résultat |
|---|---|
| OPNsense vers la passerelle VMware 192.168.5.2 | Répond |
| OPNsense vers Internet 1.1.1.1 | Répond |
| Proxmox (192.168.5.10) vers OPNsense (192.168.5.20) | Destination Host Unreachable |
| Ports de vmbr0 | nic0 et tap100i0 (carte net0 d'OPNsense), état forwarding |
| OPNsense vers Proxmox (192.168.5.10) | Répond (0,2 ms) |
| Capture ARP sur vmbr0 pendant le ping | 3 requêtes « who-has 192.168.5.20 tell 192.168.5.10 », aucune réponse |

```
22:17:46.690406 00:0c:29:0f:86:30 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.5.20 tell 192.168.5.10, length 28
22:17:47.752402 00:0c:29:0f:86:30 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.5.20 tell 192.168.5.10, length 28
22:17:48.776288 00:0c:29:0f:86:30 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.5.20 tell 192.168.5.10, length 28
```

## Analyse en cours

Les échanges fonctionnent quand OPNsense initie la communication (il envoie sa propre requête ARP et reçoit la réponse), mais pas quand une autre machine l'interroge en premier.


La carte d'OPNsense est bien branchée sur vmbr0 et communique avec la passerelle VMware, mais elle ne répond pas aux requêtes ARP de Proxmox pour 192.168.5.20. Étape suivante : observer le trafic ARP côté OPNsense sur vtnet0.
