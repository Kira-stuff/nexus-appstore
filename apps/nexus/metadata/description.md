# NEXUS — Personal Intelligence Hub

Agrégateur de veille personnel pour l'intelligence artificielle et la cybersécurité.

- Flux RSS / Atom, blogs et chaînes YouTube, collectés automatiquement et dédupliqués.
- Domaines de veille personnalisés, page de lecture, favoris, notes, recherche plein texte.
- Bibliothèque de sources recommandées dont chaque flux est réellement vérifié.
- Discovery : dépôts GitHub (API officielle et Trending), pages Web.

## Prérequis

NEXUS stocke ses données dans **Supabase** :

- **Supabase Cloud** : créez un projet, appliquez les migrations du dépôt (`supabase db push`), puis renseignez l'URL et les clés.
- **Supabase auto-hébergé** : installez Supabase séparément (il n'est pas embarqué dans cette application) et utilisez son URL.

Une image Docker NEXUS doit être disponible sur le serveur (`docker build -t nexus:latest .` dans le dépôt) ou dans un registre.

## Tâches de fond

Par défaut (`internal`), le conteneur collecte lui-même les sources toutes les 5 minutes et revérifie la bibliothèque toutes les heures : aucune configuration supplémentaire n'est nécessaire.

Documentation complète : `docs/self-hosting/README.md` dans le dépôt NEXUS.
