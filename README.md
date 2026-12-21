# 🛡️ BLACKLIST-SSH-2

Liste d'adresses IP (IPv4 et IPv6) bannies par **Fail2ban** après des tentatives d'intrusion sur le port **SSH** (force brute, essais de mots de passe) sur un deuxième serveur.

## 📄 Fichier

| Fichier | Contenu |
|---|---|
| `blacklist.txt` | Une adresse IP par ligne |

Adresse directe (brut) :

```
https://raw.githubusercontent.com/psydrmic/BLACKLIST-SSH-2/main/blacklist.txt
```

## ⚙️ Fonctionnement

1. Fail2ban surveille les connexions SSH (jail `sshd`) et bannit les adresses qui échouent trop souvent.
2. Un script récupère chaque jour les adresses bannies et les ajoute à une liste **cumulative** : une adresse déjà vue reste dans le fichier.
3. Le script publie automatiquement la liste sur ce dépôt, seulement si elle a changé.

## 🔗 Fait partie d'une compilation

Cette liste est l'une des 5 sources de [Compilation-Blacklist-IP](https://github.com/psydrmic/Compilation-Blacklist-IP), qui les fusionne chaque jour en une seule liste prête à bloquer.

## ⚠️ À savoir

- **Faux positifs possibles** : un utilisateur légitime qui se trompe de mot de passe peut être banni, et une adresse partagée (réseau d'entreprise, VPN) peut être touchée. Ajoute toujours ta propre adresse en exclusion avant de bloquer.
- **Liste cumulative** : une adresse malveillante hier peut être attribuée à un autre utilisateur demain. Ne la considère pas comme définitive.
- **Fournie sans garantie.** Teste d'abord sur un serveur non critique.
- Une adresse qui te semble bloquée par erreur ? Ouvre une *issue*.

## 📜 Licence

[MIT](https://github.com/psydrmic/Compilation-Blacklist-IP/blob/main/LICENSE)
