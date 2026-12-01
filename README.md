# NEXUS — magasin d'applications RunTipi

Magasin personnel contenant l'application **NEXUS** (Personal Intelligence Hub).

Il ne contient que la définition de l'application (`apps/nexus/` : `config.json`,
`docker-compose.yml`, description, logo) : **aucun code ni secret**. L'image Docker est privée
(`ghcr.io/kira-stuff/nexus`) ; le serveur RunTipi doit y être connecté :

```bash
echo "<jeton GitHub classique, scope read:packages>" | sudo docker login ghcr.io -u Kira-stuff --password-stdin
```

## Ajout dans RunTipi (≥ 4)

*Settings → App Stores → Add App Store* : URL de ce dépôt, puis *Update App Stores* et
installation de **NEXUS**.

## Mise à jour

1. Nouvelle version de NEXUS (tag `vX.Y.Z` → image `ghcr.io/kira-stuff/nexus:X.Y.Z`).
2. Ici : `version`, `tipi_version` + 1 et image par défaut dans `apps/nexus/config.json`.
3. RunTipi : *Update App Stores*, puis mise à jour de l'application.

Avant une mise à jour comportant des migrations : sauvegarde de la base, puis
`supabase db push` (voir `docs/self-hosting/operations.md` dans le dépôt NEXUS).
