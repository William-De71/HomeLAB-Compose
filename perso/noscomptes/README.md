# Nos Comptes

Comptes, épargne et budget du foyer.
Source et documentation : <https://github.com/William-De71/noscomptes>

```bash
cp .env.example .env   # choisir APP_PASSWORD
mkdir -p data && sudo chown 1000:1000 data   # utilisateur du conteneur
docker compose up -d
```

- Interface : `http://<ip-hôte>:3007` (port changé : 3003 est pris par Grafana).
- Données : `./data` (base `noscomptes.db`, sauvegardes automatiques dans
  `data/sauvegardes`, certificats HTTPS dans `data/tls`). Pour Kopia, ce sont
  les fichiers de `data/sauvegardes` qui font foi.
- HTTPS local : renseigner `TLS_HOSTS` dans `.env` ; l'application génère son
  propre certificat (pas besoin de mkcert), à installer une fois par appareil
  depuis `/certificat`.
- Accès : réseaux privés uniquement (403 sinon), donc aussi via le VPN wg-easy ;
  `ALLOWED_NETWORKS` pour restreindre.
- Version identique au compose du dépôt Nos Comptes, mais avec l'image publiée
  sur ghcr.io au lieu d'un `build: .`. Tant que le dépôt n'a pas de version
  publiée, l'étiquette est `main` ; passer à `NOSCOMPTES_TAG=1` ensuite.
