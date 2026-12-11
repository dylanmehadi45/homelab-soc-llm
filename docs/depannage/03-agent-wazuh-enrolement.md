# Dépannage : l'agent Wazuh d'ubuntu-victime ne s'enrôle pas

Date : 11 décembre 2026

## Symptôme

Dans /var/ossec/logs/ossec.log de l'agent (ubuntu-victime, 10.10.20.10) :

```
2026/12/11 19:55:17 wazuh-agentd: INFO: Requesting a key from server: 10.10.10.10
2026/12/11 19:57:30 wazuh-agentd: ERROR: (1208): Unable to connect to enrollment service at '[10.10.10.10]:1515'
```

L'agent démarre correctement (FIM, logcollector, syscollector actifs), mais n'obtient pas de clé auprès du manager.

## Hypothèses

| Hypothèse | Vérification |
|---|---|
| Le pare-feu OPNsense bloque VICTIMES vers 10.10.10.10:1515 (règle absente, mal saisie ou non appliquée) | `nc -zv 10.10.10.10 1515` depuis la victime (délai dépassé = blocage réseau) ; journal du pare-feu en direct filtré sur 10.10.20.10 |
| Le service d'enrôlement (wazuh-authd) n'écoute pas sur le manager | `sudo ss -tlnp | grep -E "1514|1515"` sur la VM Wazuh (connexion refusée côté victime) |

## Constats

| Test | Résultat |
|---|---|
| `ss -tlnp` sur le manager | wazuh-authd écoute sur 0.0.0.0:1515, wazuh-remoted sur 0.0.0.0:1514 |
| `nc -zv -w 5 10.10.10.10 1515` depuis la victime | Délai dépassé |

Le manager écoute bien. Le délai dépassé (et non un refus de connexion) indique que les paquets sont bloqués en chemin : la cause est dans le pare-feu OPNsense, sur la règle VICTIMES vers 10.10.10.10.

## Cause

La liste des règles OPNsense (capture 07-wazuh/29) ne contient aucune règle VICTIMES vers 10.10.10.10 TCP 1514-1515 : la règle n'avait pas été enregistrée. Les règles VICTIMES existantes ne laissent passer que le DNS vers OPNsense et Internet (! RFC1918), donc le trafic vers la zone SOC tombe sur le blocage par défaut.

## Correction

Créer la règle sur l'interface VICTIMES : Pass, IPv4, TCP, source VICTIMES net, destination 10.10.10.10/32, ports 1514 à 1515, journalisée, description « Agents des victimes vers Wazuh », puis Save et Apply.

## Vérification

| Test | Résultat |
|---|---|
| `nc -zv -w 5 10.10.10.10 1515` depuis la victime | Connection succeeded (capture 07-wazuh/31) |
| Journal de l'agent après redémarrage | 20:05:00 Valid key received ; 20:05:11 Using AES ; Connected to the server ([10.10.10.10]:1514/tcp) (capture 07-wazuh/32) |

Résolu le 11 décembre 2026 à 20:05. Le dashboard affiche l'agent 001 ubuntu-victime à l'état Active (capture 07-wazuh/33).

## Leçon retenue

Après la création d'une règle, toujours relire la liste des règles et tester le flux (nc) avant de chercher la panne ailleurs. Un délai dépassé signale un filtrage réseau ; un refus de connexion signale un service qui n'écoute pas.
