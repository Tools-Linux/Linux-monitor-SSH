# SSH Monitor

> 🇬🇧 **English**: [Read the English documentation (README.md)](README.md)

SSH Monitor est un outil de sécurité léger qui surveille les connexions SSH en temps réel et envoie une notification Discord (Webhook) dès qu'un utilisateur non autorisé se connecte à votre serveur.

Il est conçu pour aider les administrateurs système à détecter rapidement toute activité SSH suspecte et à réagir face aux accès non autorisés.

---

## Fonctionnalités

- Surveillance en temps réel des connexions SSH
- Système d'autorisation par liste blanche (whitelist IP)
- Notifications instantanées par Webhook Discord
- Détection automatique des connexions SSH non autorisées
- Léger et simple à déployer
- Gestion simple en ligne de commande (`sshmonitor`)
- Configuration facile (également pilotable depuis **Linux-Monitor Dashboard**)

---

## Prérequis

- Linux
- Bash
- `systemd`
- `jq`
- `curl`
- `python3`
- Une URL de Webhook Discord

---

## Installation

SSH Monitor utilise un script unique pour **installer, mettre à jour, réinstaller ou désinstaller** l'application :

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tools-Linux/Linux-monitor-SSH/master/install.sh)
```

L'installateur affiche automatiquement les options disponibles.

---

## Configuration

Le fichier de configuration se trouve à l'emplacement suivant :

```text
/opt/ssh-monitor/config.json
```

Il contient votre URL de Webhook Discord ainsi que la liste blanche des adresses IP autorisées.

---

## Interface en ligne de commande (CLI)

SSH Monitor installe la commande `sshmonitor`.

### Gestion du service

```bash
sshmonitor start     # Démarrer le service
sshmonitor stop      # Arrêter le service
sshmonitor restart   # Redémarrer le service
sshmonitor status    # Afficher le statut du service (et la version installée)
```

### Gestion de la liste blanche (Whitelist)

```bash
sshmonitor add <ip>     # Ajouter une adresse IP (ex : sshmonitor add 192.168.1.100)
sshmonitor remove <ip>  # Retirer une adresse IP
sshmonitor list         # Afficher la liste blanche
```

### Utilisateurs & Version

```bash
sshmonitor user     # Afficher les utilisateurs actuellement connectés et la durée de session
sshmonitor version  # Afficher la version installée (/opt/ssh-monitor/version.txt)
```

---

## Fonctionnement

SSH Monitor surveille en continu les événements d'authentification SSH sur votre serveur. Lorsqu'un utilisateur se connecte en SSH :

1. L'adresse IP source est vérifiée dans la liste blanche configurée.
2. Si l'IP est autorisée, aucune alerte n'est envoyée.
3. Si l'IP n'est pas autorisée, SSH Monitor envoie immédiatement une notification Discord contenant les détails de la connexion (utilisateur, IP source, date/heure, hostname, nom du serveur).

---

## Contribuer

Les contributions sont les bienvenues ! Consultez [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) et [SECURITY.md](SECURITY.md).

## Licence

Ce projet est distribué sous licence MIT. Voir [LICENSE](LICENSE).

Copyright © 2026 **Tools-Linux**.
