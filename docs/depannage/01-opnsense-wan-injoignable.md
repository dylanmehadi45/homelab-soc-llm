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

## Cause

La table ARP d'OPNsense (`arp -an`) liste les adresses locales de chaque interface. Sur vtnet0, l'adresse locale est 192.168.5.129, l'ancienne adresse obtenue par DHCP, et non 192.168.5.20. La configuration enregistrée (affichée dans le menu de la console) indique bien 192.168.5.20, mais elle n'a pas été appliquée à l'interface : le client DHCP a conservé l'ancienne adresse. OPNsense ne répond donc pas aux requêtes ARP pour 192.168.5.20, et ses propres pings sortaient avec l'adresse .129.

```
? (192.168.5.129) at bc:24:11:0d:dc:c1 on vtnet0 permanent [ethernet]
```

## Correction

Redémarrage d'OPNsense pour appliquer la configuration enregistrée, puis vérification de l'adresse de vtnet0 avec `ifconfig vtnet0`.

```
inet 192.168.5.20 netmask 0xffffff00 broadcast 192.168.5.255
```

Résultat : l'adresse fixe est appliquée, et la page de connexion de l'interface web s'affiche sur https://192.168.5.20.

## Historique de l'analyse

Les échanges fonctionnent quand OPNsense initie la communication (il envoie sa propre requête ARP et reçoit la réponse), mais pas quand une autre machine l'interroge en premier.


La carte d'OPNsense est bien branchée sur vmbr0 et communique avec la passerelle VMware, mais elle ne répond pas aux requêtes ARP de Proxmox pour 192.168.5.20. Étape suivante : observer le trafic ARP côté OPNsense sur vtnet0.
