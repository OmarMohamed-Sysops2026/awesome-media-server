# Awesome Media Server 🎬

Serveur multimédia auto-hébergé, orchestré avec **Docker Compose** : recherche, téléchargement et streaming de films libres de droits.

Projet réalisé lors d'un hackathon de la formation **Administrateur Système DevOps / Cloud (RNCP 6) – La Capsule** (octobre 2026).

## Architecture

```
  Recherche              Téléchargement             Streaming
┌──────────┐  torrent  ┌──────────┐   fichiers   ┌──────────┐
│ Jackett  │ ────────► │  Deluge  │ ───────────► │ Jellyfin │ ──► navigateur
│  :9117   │           │  :8112   │ ./downloads  │  :8096   │
└──────────┘           └──────────┘  (partagé)   └──────────┘
```

## Services

| Service  | Rôle                                                        | Port(s)                        | Image                          |
|----------|-------------------------------------------------------------|--------------------------------|--------------------------------|
| Jackett  | Moteur de recherche de torrents (indexer Internet Archive)  | 9117                           | `lscr.io/linuxserver/jackett`  |
| Deluge   | Client BitTorrent avec interface web                        | 8112 (web), 6881 TCP/UDP (P2P) | `lscr.io/linuxserver/deluge`   |
| Jellyfin | Médiathèque et streaming                                    | 8096                           | `lscr.io/linuxserver/jellyfin` |

## Choix techniques

- **Un seul `docker-compose.yml`** : les 3 services se lancent et s'arrêtent ensemble.
- **Volumes persistants** (`./config/<service>`) : la configuration survit à la suppression des conteneurs.
- **Dossier partagé `./downloads`** : monté dans Deluge (`/downloads`) et dans Jellyfin (`/data/movies`), ce qui permet l'import automatique des films téléchargés.
- **`PUID` / `PGID` = 1000** : les conteneurs créent les fichiers avec mon utilisateur, pas en root.
- **`restart: unless-stopped`** : les services redémarrent automatiquement après un redémarrage du serveur.
- **Secrets et médias exclus de Git** (`.gitignore`) : `config/` contient la clé API de Jackett et les identifiants de Deluge.

## Lancer le projet

```bash
git clone <url-du-depot>
cd media-server
docker compose up -d
docker compose ps
```

Interfaces : Jellyfin `http://localhost:8096` · Deluge `http://localhost:8112` · Jackett `http://localhost:9117`

## Ce que j'ai appris

- Orchestrer plusieurs conteneurs avec Docker Compose
- Rendre les données persistantes avec des volumes
- Faire collaborer des applications grâce à un volume partagé
- Garder les secrets hors du dépôt Git

## Pistes d'amélioration

- Épingler les versions des images (au lieu de `latest`) pour des déploiements reproductibles
- Centraliser les variables (`PUID`, `TZ`…) dans un fichier `.env`
- Ajouter un réseau Docker dédié et des healthchecks
- Placer un reverse proxy (Traefik ou Nginx) avec HTTPS devant les interfaces

## Note légale

Projet pédagogique, utilisé uniquement avec des contenus libres de droits (ex. *Big Buck Bunny*, Blender Foundation, licence CC BY).
