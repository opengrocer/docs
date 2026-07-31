# Décisions et impasses

Ce que le projet a appris, et pourquoi il est bâti ainsi. Écrit pour éviter à
quiconque — y compris nous dans six mois — de refaire les chemins qui ne mènent
nulle part.

*Établi le 31 juillet 2026, sur Carrefour.*

---

## 1. L'automatisation serveur du panier est fermée

**Trois murs successifs, dans l'ordre où on les a heurtés.**

| Tentative | Résultat |
|---|---|
| Connexion par SSO Google | ❌ Google refuse l'authentification depuis un navigateur piloté — protection anti-hameçonnage, délibérée |
| Transfert des cookies du navigateur habituel | ❌ session liée à l'empreinte, ou cookie d'auth jamais écrit sur disque |
| Compte email + mot de passe | ❌ **Cloudflare Turnstile** sur la page de connexion |

**Le catalogue, lui, n'est pas protégé.** Recherche et prix sont accessibles sans
compte. Seule la page de connexion l'est.

**Ne pas tenter de contourner.** Les navigateurs modifiés (`patchright`,
`camoufox`) reconstruisent l'outillage des attaques par interception, cassent à
chaque mise à jour, et exposent le compte de l'utilisateur à un signalement.

**→ D'où l'architecture par extension** : le remplissage s'exécute dans le
navigateur de l'utilisateur, avec sa session. Ce n'est pas un robot qui se fait
passer pour quelqu'un, c'est le navigateur qui exécute ce qu'on lui demande. Il
n'y a rien à détecter.

---

## 2. Ne jamais conclure d'un test `curl`

`curl` reçoit un 403 sur presque tous les sites d'enseigne — empreinte TLS et
absence de JavaScript. **Seul un vrai navigateur est concluant.**

Test refait avec Playwright Firefox :

| Enseigne | curl | vrai navigateur |
|---|---|---|
| Auchan | 200 | ✅ |
| **Carrefour** | 403 | ✅ (429 si trop rapide) |
| Leclerc | 403 | ⚠️ sélection du magasin requise |
| Intermarché | 403 | ❌ bloque réellement |

Un seul des quatre bloque vraiment, pas trois.

---

## 3. Pièges d'extraction

**Le prix est découpé en éléments séparés** dans le DOM : `2` / `,59` / `€`. Une
regex `\d+,\d{2}` ne matche jamais. C'est ce qui a fait croire pendant une heure
que les prix demandaient une connexion — ils sont publics.

**Le nom du produit ne doit pas venir du DOM seul.** Les bandeaux promotionnels
(« Ma communauté recommande », « Nos clients adorent ») sont plus longs que le
nom. Garde-fou : **le slug de l'URL contient toujours le vrai nom**, on l'utilise
si l'extrait du DOM ne le recoupe pas.

**La première `<img>` d'une carte est souvent le badge fidélité.** Ne garder que
les visuels hébergés sur `media.carrefour.fr`.

**Les visuels existent en plusieurs tailles** : `p_200x200` servi par défaut,
`p_400x400` et `p_540x540` disponibles. `p_300x300` et `p_800x800` renvoient 404.

**L'EAN est le suffixe numérique du slug produit** — et Carrefour est atteignable
par EAN : une recherche sur le code renvoie exactement le bon produit. C'est la
clé de jointure avec Open Food Facts.

**Rate limiting** : 429 si on enchaîne. 8 s entre deux recherches en interactif,
davantage en collecte.

---

## 4. Sources de prix

| Source | Rôle | Verdict |
|---|---|---|
| **Open Food Facts** | catalogue par EAN — nom, marque, quantité, image, nutrition | ✅ gratuit, légal, riche |
| **Scraping côté client** | prix du jour | ✅ chez l'utilisateur, avec sa session |
| **Tickets de caisse** | historique — **prix réellement payé**, remises fidélité comprises | ✅ données de l'utilisateur, base incontestable |
| Historique de commandes du compte | idem, mais rétroactif et automatique | à tester — probablement la meilleure source |
| Open Prices | — | ❌ 283 k relevés mais **épars et imprévisible** ; bien couvert sur les grandes marques, presque rien sur les MDD |
| Relevé quotidien centralisé | — | ❌ **abandonné** : extraction répétée et systématique, c'est le profil le plus exposé |

---

## 5. Deux natures de données, deux destinations

C'est la coupure structurante du projet.

| | Prix | Consommation |
|---|---|---|
| Nature | fait public une fois détaché | **donnée personnelle forte** |
| Peut révéler | rien | religion, santé, revenus |
| Destination | mutualisé, publiable | **reste chez l'utilisateur** |
| Intérêt collectif | oui — c'est le commun | aucun |

« Les bananes bio étaient à 1,99 € le 31/07 chez Carrefour Villefranche »
n'appartient à personne. « Cette personne achète du halal et trois boîtes d'œufs
par semaine » est intime.

**On coupe le lien à l'ingestion.** Le calcul de consommation peut alors tourner
entièrement en local : rien à héberger, rien à sécuriser, rien à déclarer.

---

## 6. Ce qui n'existe pas

Vérifié, pas supposé :

- **Aucune enseigne française n'expose d'API de commande.**
- **Aucun serveur MCP français.** Ceux qui existent — [Kroger](https://github.com/CupOfOwls/kroger-mcp) 🇺🇸, [Albert Heijn](https://lobehub.com/mcp/mrserzhan-ah-mcp) 🇳🇱, Coles/Woolworths 🇦🇺 — sont tous bâtis sur des API officielles publiques. En France il n'y a rien sur quoi bâtir.
- **Les projets open source français sont tous en lecture seule** ([scrapy_auchan-product-price](https://github.com/germainlefebvre4/scrapy_auchan-product-price), [go-auchan-drive-checker](https://github.com/nlevee/go-auchan-drive-checker)). Personne ne publie d'automatisation de panier authentifié.
- **MongoDB a supprimé l'API Data et les endpoints HTTPS d'Atlas** le 30 septembre 2025 — un navigateur ne peut plus atteindre Atlas sans couche HTTP maison.

---

## 7. Choix d'architecture

**Le serveur décide, le client exécute.** L'extension envoie un instantané de la
page (URL, boutons visibles) et reçoit **une seule action**. Aucune logique
métier côté client.

Raison décisive : **une validation de store prend de quelques heures à plusieurs
semaines**. Si les sélecteurs vivaient dans l'extension, chaque changement du
site bloquerait tous les utilisateurs le temps de la revue. Là, on corrige le
serveur et tout le monde est réparé dans la minute.

**Le scraping reste en Python** alors que l'application est en TypeScript. Ce
n'est pas de la dette : c'est la partie fragile et déboguée, la réécrire
n'apporterait qu'un langage unique contre un vrai risque de régression. La
machine à états de l'agent, elle, a été portée — c'est du `if/else`.

---

## 8. Ce qui reste ouvert

- **Rapprochement ticket → catalogue.** Les tickets ne portent **pas d'EAN**, seulement des libellés tronqués (« 1KG FROM.BLC CAMPA »). Sans lui, pas de croisement avec Open Food Facts.
- **Historique de commandes du compte** : accessible ? parsable ? Ce serait la meilleure source d'historique.
- **Deuxième enseigne** : c'est elle qui dira si l'abstraction du scraper tient.
- **Point d'entrée JSON du catalogue** : `/api/marketing/search` existe et ne demande aucune clé — seulement l'en-tête `x-requested-with: XMLHttpRequest` — mais renvoie du contenu marketing, pas les produits. Ceux-ci arrivent dans le document lui-même, sous une forme que nous n'avons pas percée.
