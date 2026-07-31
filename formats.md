# Formats de données

Les fichiers de `listes/` ne sont pas versionnés — ils contiennent le panier,
l'historique d'achats et le cache produits d'un utilisateur réel.

## `panier.json` — la liste en cours

```json
[{ "nom": "Pommes de terre Grenaille Bio",
   "url": "https://www.carrefour.fr/p/...-3523680466715",
   "prix": 2.29, "prix_kg": "3.05€/KG",
   "image": "https://media.carrefour.fr/.../p_200x200/...", "qte": 1 }]
```

## `faits.json` — ce que l'agent a déjà mis au panier

Un tableau d'URLs. Écrit après chaque ajout : un redémarrage perd la position du
run, pas le travail.

## `cache.json` — résultats de recherche, TTL 7 jours

```json
{ "bio:pois chiches": { "date": "2026-07-31T18:12:03",
                        "url": "https://www.carrefour.fr/s?q=...",
                        "produits": [ … ] } }
```

Clé : `bio:` + terme normalisé. Une recherche coûte 8 s ; le cache ramène une
liste déjà connue à moins de 0,1 s.

## `historique-prix.jsonl` — un relevé par produit et par date

Append-only, une ligne JSON par relevé. **Format pensé pour être publiable tel
quel** — identifiant stable, enseigne explicite, prix ET prix à l'unité de
mesure, dont la divergence révèle la shrinkflation.

```json
{"date":"2026-07-31","ean":"3560071421106","enseigne":"carrefour",
 "nom":"Pois chiches Bio CARREFOUR BIO","format":"680g",
 "prix":3.29,"prix_unite":7.83,"unite":"kg",
 "terme":"pois chiches","url":"https://www.carrefour.fr/p/..."}
```

Un historique ne se réécrit pas : on n'omet rien qu'on regretterait.

## Tickets de caisse

Sortie de `scripts/ticket.py --jsonl`. Le **prix réellement payé**, remises
immédiates et avantages fidélité déduits — ce qu'aucun relevé en ligne ne donne.

```json
{"date":"2026-07-31","enseigne":"carrefour","magasin":"MARKET VILLEFRANCHE-SUR-SAÔNE",
 "source":"ticket","libelle":"4 OEUFS BIO GROS C","tva":5.5,"qte":1,
 "prix_unitaire":1.99,"montant":1.99,"remise":0.0,"fidelite":0.6,"prix_paye":1.39}
```

**Le numéro de carte de fidélité, présent sur le ticket, n'est jamais extrait.**
Règle de code, pas bonne intention.
