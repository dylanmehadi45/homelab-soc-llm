# Scénario 2 : bruteforce SSH depuis la zone Attaquant

Date : 15 décembre 2026

## Objectif

Simuler un accès initial par force brute sur le SSH d'une victime, vérifier la détection native de Wazuh et combler ses manques.

## Attaque

| Élément | Valeur |
|---|---|
| Source | kali-attaquante, 10.10.30.10 (zone Attaquant) |
| Cible | ubuntu-victime, 10.10.20.10, port 22, compte adminlab |
| Dictionnaire | 50 premiers mots de passe de rockyou (`zcat /usr/share/wordlists/rockyou.txt.gz \| head -50 > mdp.txt`) |
| Commande | `hydra -l adminlab -P mdp.txt -t 4 -V ssh://10.10.20.10` |
| Techniques MITRE | T1110.001 Password Guessing, T1078 Valid Accounts, T1021.004 Remote Services: SSH |

## Résultat côté attaquant

Le mot de passe d'adminlab fait partie des 50 plus courants : hydra le trouve en quelques secondes. La faiblesse est volontaire (poste mal sécurisé simulé), mais elle illustre le risque d'un mot de passe courant exposé en SSH.

## Détection native

| Règle | Niveau | Signification |
|---|---|---|
| 5760 | 5 | Échec d'authentification SSH, IP source extraite |
| 5763 | 10 | Bruteforce SSH (plusieurs échecs de la même IP), T1110 |
| 2502 | 10 | Utilisateur ayant raté son mot de passe plusieurs fois |
| 5715 | 3 | Connexion SSH réussie depuis 10.10.30.10 |

Problème : l'événement le plus grave, la connexion réussie de l'attaquant, n'est classé qu'en niveau 3. La règle native de corrélation « échecs puis succès » (40112) ne s'est pas déclenchée.

## Analyse

Capture 08-scenarios/10 : le succès (20:53:26.0) est journalisé avant les échecs (20:53:26.1 et après). sshd enregistre un succès immédiatement, mais retarde l'enregistrement d'un échec (délai PAM). Avec 4 tâches parallèles et un mot de passe trouvé dans le premier lot, le succès précède les échecs : une corrélation « échecs, puis succès » ne peut pas fonctionner.

## Règles personnalisées

| Règle | Niveau | Logique | Résultat |
|---|---|---|---|
| 100101 | 13 | Succès SSH après au moins un échec de la même IP de la zone Attaquant (120 s) | Ne se déclenche pas avec hydra rapide (ordre des journaux) ; conservée pour un bruteforce lent |
| 100102 | 13 | Tout succès SSH (5715) depuis 10.10.30.0/24 : aucun usage légitime depuis cette zone | Déclenchée à 20:56:22, avec l'IP et le compte dans la description (captures 08-scenarios/11 et 12) |

## Réponse proposée

- Isoler la victime ou bloquer 10.10.30.10 sur OPNsense.
- Changer le mot de passe d'adminlab, désactiver l'authentification SSH par mot de passe (clés uniquement), limiter SSH aux zones d'administration.
- Rechercher les actions de l'attaquant après la connexion (scénario 3 : élévation de privilèges).
- Transmettre l'alerte 100102 au LLM pour qualification.
