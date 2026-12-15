# Scénario 1 : reconnaissance réseau depuis la zone Attaquant

Date : 15 décembre 2026

## Objectif

Vérifier que la segmentation empêche Kali d'explorer la zone SOC, et que le SOC détecte la tentative.

## Attaque

| Élément | Valeur |
|---|---|
| Source | kali-attaquante, 10.10.30.10 (zone Attaquant, vmbr3) |
| Cible | 10.10.10.10 (VM Wazuh, zone SOC) |
| Commande | `sudo nmap -Pn -sS -p 1-200 10.10.10.10` |
| Technique MITRE | T1046 Network Service Discovery |

## Résultat côté attaquant

Les 200 ports sont « filtered » : OPNsense jette les paquets sans répondre. L'attaquant n'apprend rien sur le SOC (capture 06-kali/46).

## Détection

| Étape | Élément |
|---|---|
| Blocage | Règle par défaut d'OPNsense (n° 8) sur l'interface ATTAQUANT (vtnet3) |
| Collecte | Syslog UDP 514 d'OPNsense (filterlog) vers wazuh-remoted (10.10.10.10) |
| Décodage | Décodeur pf : action, protocole, srcip, dstip, ports (capture 07-wazuh/50) |
| Règle native | 87701 (blocage isolé, sans alerte), puis 87702 (rafale de blocages, T1110) |
| Règle personnalisée | 100100 : 10 blocages de la même source de 10.10.30.0/24 en 30 s, niveau 10, T1046 (capture 07-wazuh/55) |

## Analyse

La règle native 87702 a bien vu le scan, mais :

- elle a aussi produit deux faux positifs à partir du bruit du WAN (176.58.90.207) ;
- son silence de 240 s est global : le bruit du WAN pouvait masquer le scan ;
- son mapping MITRE (T1110 Brute Force) ne correspond pas à un scan.

La règle 100100 corrige ces trois points : limitée à la zone Attaquant, indépendante du silence de 87702, mappée en T1046. Détail de l'analyse dans docs/depannage/05-syslog-opnsense-sans-alerte.md.

## Réponse proposée

- Vérifier dans la Live View d'OPNsense l'étendue du scan (ports et cibles).
- Aucune action de blocage supplémentaire : la politique par défaut a déjà tout refusé.
- Transmettre l'alerte au LLM pour qualification (partie du binôme).
