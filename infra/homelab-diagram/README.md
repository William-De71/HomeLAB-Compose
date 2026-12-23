# Homelab Diagram

Éditeur de schémas réseau du homelab (ports de switch, VLAN, serveurs, VM et
conteneurs), dans le navigateur.
Source et documentation : <https://github.com/Goblinmine/homelab-diagram>

```bash
cp .env.example .env
docker compose up -d
```

- Interface : `http://<ip-hôte>:8098` (port changé : 8080 est pris par Zigbee2MQTT).
- **Aucune donnée côté serveur** : les schémas sont enregistrés automatiquement
  dans le navigateur, et dans les fichiers `.homelab.json` qu'on enregistre.
  Ce sont ces fichiers qu'il faut sauvegarder, pas le conteneur. Chaque adresse
  a sa propre sauvegarde automatique : avant de changer d'adresse (IP → nom
  local), enregistrer le schéma en fichier puis le rouvrir.
- En HTTP simple, le navigateur bloque « Ouvrir depuis le presse-papiers », et
  Chrome/Edge téléchargent les fichiers au lieu de demander où les enregistrer.
- **Assistant IA (MCP)** : définir `HOMELAB_MCP_TOKEN`, puis
  `claude mcp add --transport http homelab-diagram http://<ip-hôte>:8098/mcp --header "Authorization: Bearer <jeton>"`.
  Le jeton se saisit aussi une fois par navigateur dans « Connect an assistant ».
- **Export par script** (`HOMELAB_EXPORT_API=true`) :
  `curl --fail-with-body --data-binary @lab.homelab.json http://<ip-hôte>:8098/api/export -o lab.png`.
  Pas d'authentification sur cette API.
- Seule requête sortante : les icônes de services, prises sur le CDN
  dashboard-icons au moment où on les choisit.
