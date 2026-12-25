# RoomBook

API de reservation de salles : Flask, PostgreSQL, Redis et nginx, orchestres avec Docker Compose.

## Lancer le projet

```bash
git clone URL_DU_DEPOT roombook && cd roombook
cp .env.example .env
docker compose up -d --build
```

Puis ouvrir http://localhost:8000/salles

Avant le premier lancement, changez le mot de passe dans `.env`. Ce fichier n'est jamais versionne.

## Architecture

| Service | Image | Reseaux | Port publie |
|---|---|---|---|
| proxy | nginx:alpine | frontend | 8000 |
| api | construite depuis `api/` | frontend, backend | aucun |
| db | postgres:16 | backend | aucun |
| cache | redis:7-alpine | backend | aucun |
| adminer (profil `outils`) | adminer | backend | 8080 |

Le proxy ne peut joindre ni la base ni le cache.

## Commandes utiles

```bash
docker compose ps                                              # etat des services
docker compose up -d --scale api=3 && docker compose restart proxy   # trois copies de l'API
docker compose --profile outils up -d                          # Adminer sur http://localhost:8080
docker compose down                                            # arrete tout, garde les donnees
```
