# United States API

**[Interface SSR sur Vercel](https://united-states-api-lina-a760.vercel.app)** · [API JSON](https://united-states-api-lina-a760.vercel.app/api/states)
**[Dépôt GitHub](https://github.com/lina-techno/united-states-administrative-states-api)**

Les 50 États des États-Unis, leurs codes postaux et leurs capitales. Washington D.C. n’est pas un État.

## Stack

Node.js 22 · JavaScript ESM · Vercel Functions · HTML SSR · CSS · JSON.

## API

- `GET /api/states` : liste complète.
- `GET /api/states?q=...` : filtre.
- `GET /api/states?code=...` : code exact.
- `GET /` : table HTML générée côté serveur.

## Sources

Liste des 50 États, codes postaux et capitales. Référence : https://www.census.gov/library/reference/code-lists/ansi.html

## Déploiement

`npx vercel dev` pour le développement ; hébergement sur Vercel avec fonctions Node.js. Aucun compte ni base de données.

## Version du 1er janvier 2027

Sources et interface mises à jour à partir de l’archive fournie. Les dépendances générées, caches et secrets locaux sont exclus du dépôt.
