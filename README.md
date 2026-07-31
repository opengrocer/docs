# Documentation OpenGrocer

Ce que le projet a appris, et pourquoi il est bâti ainsi.

| | |
|---|---|
| [`decisions.md`](decisions.md) | **à lire en premier** — les impasses, pour ne pas les refaire |
| [`juridique.md`](juridique.md) | `robots.txt`, droit sui generis, RGPD, règles de conduite |
| [`protocole.md`](protocole.md) | contrat entre l'extension et l'app — **le seul point de synchronisation entre dépôts** |
| [`formats.md`](formats.md) | structure des fichiers de données |

## Les dépôts

| | |
|---|---|
| [`app`](https://github.com/opengrocer/app) | application web et API — décide |
| [`extension`](https://github.com/opengrocer/extension) | Chrome, Firefox, Edge — exécute |
| [`core`](https://github.com/opengrocer/core) | scraper et parseurs (Python) |
| `docs` | ici |

**AGPL-3.0** — une version hébergée doit publier ses sources.
