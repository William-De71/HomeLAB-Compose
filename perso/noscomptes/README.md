# Nos Comptes

Comptes, épargne et budget du foyer.
Source et documentation : <https://github.com/William-De71/noscomptes>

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
mkdir -p /opt/noscomptes/data && cd /opt/noscomptes
U=https://raw.githubusercontent.com/William-De71/HomeLAB-Compose/main/perso/noscomptes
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

**1. Télécharger** `noscomptes-ca.cer` depuis `http://<ip-du-serveur>:3007/certificat`
(accessible sans connexion). Si le navigateur passe de lui-même en `https://`,
accepte l'avertissement cette fois-ci (Avancé › Continuer vers le site) : la page
propose le même fichier. Ou en ligne de commande :

```bash
curl -fo noscomptes-ca.cer http://<ip-du-serveur>:3007/certificat/noscomptes-ca.cer
```

**2. L'installer** selon l'appareil :

| Appareil | Étapes |
|---|---|
| **Android** | Paramètres, chercher « certificat CA » › Installer quand même › choisir le fichier |
| **iPhone, iPad** | Télécharger avec **Safari** › Réglages › Profil téléchargé › Installer, puis Réglages › Général › Informations › Réglages des certificats › **activer la confiance totale** |
| **Windows** | Double-clic › Installer le certificat › Utilisateur actuel › magasin « Autorités de certification racines de confiance » |
| **Fedora** | `sudo trust anchor --store noscomptes-ca.cer` |
| **Debian, Ubuntu** | Importer le fichier dans le navigateur (lignes Firefox et Chrome) |
| **Mac** | Double-clic › Trousseau « Session », puis Se fier › « Toujours approuver » |
| **Firefox**, si l'avertissement persiste | Paramètres › Vie privée et sécurité › Afficher les certificats › Autorités › Importer, cocher « identifier des sites web » |
| **Chrome, Chromium sous Linux**, si l'avertissement persiste | `chrome://certificate-manager` › importer dans les certificats de confiance |

**3. Vérifier** : ferme complètement le navigateur, puis ouvre
`https://<ip-du-serveur>:3007`. L'avertissement doit avoir disparu. Utilise
exactement une adresse de `TLS_HOSTS`, le certificat ne vaut que pour elles.

**4. Sur le téléphone**, ajoute ensuite (ou de nouveau) l'application à l'écran
d'accueil depuis l'adresse en `https://`.

## À savoir

- Interface : `http://<ip-hôte>:3007` (port changé : 3003 est pris par Grafana).
- Données : `./data` (base `noscomptes.db`, sauvegardes automatiques dans
  `data/sauvegardes`, certificats HTTPS dans `data/tls`). Pour Kopia, ce sont
  les fichiers de `data/sauvegardes` qui font foi.
- HTTPS local : renseigner `TLS_HOSTS` dans `.env` ; l'application génère son
  propre certificat (pas besoin de mkcert), à installer une fois par appareil
  depuis `/certificat`.
- Mises à jour : signalées dans le menu. Pour le bouton « Mettre à jour
  maintenant », décommenter `COMPOSE_PROFILES=updater` dans `.env`, y mettre un
  `WATCHTOWER_TOKEN` (`openssl rand -hex 32`), puis `docker compose up -d`.
  Watchtower a accès à Docker, mais n'agit que sur Nos Comptes et à sa demande.
- Accès : réseaux privés uniquement (403 sinon), donc aussi via le VPN wg-easy ;
  `ALLOWED_NETWORKS` pour restreindre.
- Version identique au compose du dépôt Nos Comptes, mais avec l'image publiée
  sur ghcr.io au lieu d'un `build: .`. Tant que le dépôt n'a pas de version
  publiée, l'étiquette est `main` ; passer à `NOSCOMPTES_TAG=1` ensuite.
