# Dépannage : journaux OPNsense reçus mais aucune alerte dans Wazuh

Date : 15 décembre 2026

## Symptôme

OPNsense envoie ses journaux de pare-feu (filterlog) à Wazuh en syslog UDP 514. tcpdump sur la VM Wazuh montre bien les lignes, dont les blocages de Kali (10.10.30.10 vers 10.10.10.10:443, règle par défaut 8, interface vtnet3). Pourtant, la recherche `data.srcip: 10.10.30.10` dans Threat Hunting ne renvoie aucun résultat.

## Analyse

Le format filterlog d'OPNsense est le même CSV que celui de pfSense. Wazuh 4.14 le traite avec :

- le décodeur `pf` (fichier 0455-pfsense_decoders.xml), qui extrait l'action, le protocole, les IP et les ports ;
- les règles 87700 à 87702 (fichier 0540-pfsense_rules.xml).

| Règle | Niveau | Rôle |
|---|---|---|
| 87700 | 0 | Regroupe tous les événements filterlog |
| 87701 | 5 | Blocage unique, avec l'option `no_log` : aucune alerte n'est enregistrée |
| 87702 | 10 | 18 blocages ou plus depuis la même IP en 45 secondes (puis silence de 240 s), MITRE T1110 |

Un blocage isolé (un test nc) ne produit donc volontairement aucune alerte. Seule une rafale de blocages, comme un scan, déclenche la règle 87702.

## Vérifications

- wazuh-logtest sur une ligne réelle (capture 07-wazuh/50) : décodeur pf, action block, srcip 10.10.30.10, dstip 10.10.10.10, dstport 443, protocole tcp, règle 87701 niveau 5. Le décodage fonctionne.
- Scan nmap depuis Kali vers 10.10.10.10 : 3 alertes 87702 de niveau 10 visibles dans Threat Hunting (capture 07-wazuh/51). La chaîne OPNsense, syslog, Wazuh fonctionne.
- Limite constatée : la règle 87702 est rattachée à MITRE T1110 (Brute Force), alors qu'un scan relève de T1046 (Network Service Discovery). Une règle personnalisée corrigera ce mapping.

## Pour la suite

La règle 87701 avec `no_log` évite de noyer Wazuh sous les blocages du WAN. Pour le projet, une règle personnalisée pourra relever en alerte les blocages venant de la zone Attaquant (10.10.30.0/24) vers le SOC, plus graves qu'un bruit Internet.

## Faux positifs et masquage du scan

Les 3 alertes 87702 du 15 décembre (capture 07-wazuh/53) :

| Heure | Source | Interprétation |
|---|---|---|
| 20:20:55 | 176.58.90.207 | Bruit WAN : paquets d'un serveur Internet (port source 443) arrivant hors connexion sur le WAN d'OPNsense |
| 20:25:05 | 176.58.90.207 | Même bruit, 4 minutes plus tard (fin du silence ignore=240) |
| 20:29:06 | 10.10.30.10 | Scan nmap de Kali (scénario 1) |

Le délai `ignore="240"` de la règle 87702 s'applique à la règle entière, pas à chaque source. Le bruit du WAN la redéclenche toutes les 4 minutes. Le scan de Kali n'a été détecté que parce qu'il a commencé juste à la fin d'une période de silence (alerte une seconde après) : quelques secondes plus tôt, il aurait été masqué.

## Correction : règle personnalisée 100100

Fichier `config/wazuh/local_rules.xml`, à copier dans `/var/ossec/etc/rules/local_rules.xml` :

- s'appuie directement sur 87701, donc indépendante du silence de 87702 ;
- ne concerne que la zone Attaquant (10.10.30.0/24) : le bruit du WAN ne la déclenche pas ;
- 10 blocages de la même source en 30 secondes, niveau 10 ;
- MITRE T1046 (Network Service Discovery) au lieu de T1110 (Brute Force).
