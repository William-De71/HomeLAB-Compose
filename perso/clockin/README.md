# Clockin

Suivi du temps de travail.
Source et documentation : <https://github.com/William-De71/clockin>

## Installation

Sur une machine à **adresse IP fixe** avec Docker, en `root` (sinon, avec `sudo`).

**1. Docker**, s'il n'est pas déjà installé (Debian, Ubuntu) :

```bash
apt update && apt install -y curl ca-certificates
curl -fsSL https://get.docker.com | sh
```

Dans un conteneur LXC Proxmox, activer `nesting` et `keyctl` depuis l'hôte :

```bash
pct set <ID> --features nesting=1,keyctl=1
pct reboot <ID>
```

**2. Fichiers** :

```bash
mkdir -p /opt/clockin/data && cd /opt/clockin
U=https://raw.githubusercontent.com/William-De71/HomeLAB-Compose/main/perso/clockin
curl -fsSL $U/compose.yaml -o compose.yaml
curl -fsSL $U/.env.example -o .env
chown 1000:1000 data   # utilisateur du conteneur
chmod 600 .env
```

**3. Configuration** : dans `.env`, choisir `APP_PASSWORD` et, pour le HTTPS,
mettre l'IP fixe dans `TLS_HOSTS`.

**4. Lancement** :

```bash
docker compose up -d
docker compose ps      # « healthy » après quelques secondes
```

## Installer le certificat

Avec `TLS_HOSTS` seulement, une fois par appareil. Les mêmes étapes sont affichées dans l'application.

**1. Télécharger** `clockin-ca.cer` depuis `http://<ip-du-serveur>:3008/certificat`
(accessible sans connexion). Si le navigateur passe de lui-même en `https://`,
accepte l'avertissement cette fois-ci (Avancé › Continuer vers le site) : la page
propose le même fichier. Ou en ligne de commande :

```bash
curl -fo clockin-ca.cer http://<ip-du-serveur>:3008/certificat/clockin-ca.cer
```

**2. L'installer** selon l'appareil :

| Appareil | Étapes |
|---|---|
| **Android** | Paramètres, chercher « certificat CA » › Installer quand même › choisir le fichier |
| **iPhone, iPad** | Télécharger avec **Safari** › Réglages › Profil téléchargé › Installer, puis Réglages › Général › Informations › Réglages des certificats › **activer la confiance totale** |
| **Windows** | Double-clic › Installer le certificat › Utilisateur actuel › magasin « Autorités de certification racines de confiance » |
| **Fedora** | `sudo trust anchor --store clockin-ca.cer` |
| **Debian, Ubuntu** | Importer le fichier dans le navigateur (lignes Firefox et Chrome) |
| **Mac** | Double-clic › Trousseau « Session », puis Se fier › « Toujours approuver » |
| **Firefox**, si l'avertissement persiste | Paramètres › Vie privée et sécurité › Afficher les certificats › Autorités › Importer, cocher « identifier des sites web » |
| **Chrome, Chromium sous Linux**, si l'avertissement persiste | `chrome://certificate-manager` › importer dans les certificats de confiance |

**3. Vérifier** : ferme complètement le navigateur, puis ouvre
`https://<ip-du-serveur>:3008`. L'avertissement doit avoir disparu. Utilise
exactement une adresse de `TLS_HOSTS`, le certificat ne vaut que pour elles.

**4. Sur le téléphone**, ajoute ensuite (ou de nouveau) l'application à l'écran
d'accueil depuis l'adresse en `https://`.

## À savoir

- Interface : `http://<ip-hôte>:3008` (port changé : 3004 est pris par Uptime Kuma).
- Données : `./data` (base `clockin.db`, sauvegardes automatiques dans
  `data/sauvegardes`, certificats HTTPS dans `data/tls`). Pour Kopia, ce sont
  les fichiers de `data/sauvegardes` qui font foi.
- HTTPS local : renseigner `TLS_HOSTS` dans `.env` ; l'application génère son
  propre certificat (pas besoin de mkcert), à installer une fois par appareil
  depuis `/certificat`.
- Mises à jour : signalées dans le menu. Pour le bouton « Mettre à jour
  maintenant », décommenter `COMPOSE_PROFILES=updater` dans `.env`, y mettre un
  `WATCHTOWER_TOKEN` (`openssl rand -hex 32`), puis `docker compose up -d`.
  Watchtower a accès à Docker, mais n'agit que sur Clockin et à sa demande.
- Accès : réseaux privés uniquement (403 sinon), donc aussi via le VPN wg-easy ;
  `ALLOWED_NETWORKS` pour restreindre.
- Premier lancement : importer un tableur LibreOffice (`.ods`), ou ajouter ses
  lieux de travail à la main.
- Version identique au compose du dépôt Clockin, mais avec l'image publiée sur
  ghcr.io au lieu d'un `build: .`. `CLOCKIN_TAG=1` suit toutes les versions 1.x.
