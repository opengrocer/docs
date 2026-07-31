# Protocole agent — v1

Contrat entre l'**extension** (exécuteur) et l'**api** (décideur).

> Ces deux briques vivent dans des dépôts séparés. Ce document est donc leur
> seul point de synchronisation : **toute évolution incompatible incrémente la
> version**, et les deux côtés la déclarent.

---

## Principe

L'extension ne contient aucune logique métier. À chaque page, elle envoie un
**instantané** et reçoit **une seule action**.

Ce découpage a une raison précise : une validation de store prend de quelques
heures à plusieurs semaines. Si les sélecteurs vivaient dans l'extension, chaque
changement du site bloquerait tous les utilisateurs le temps de la revue.

```
extension ──── instantané ────> app
          <──── 1 action ─────
```

---

## `POST /agent/next`

### Requête

```json
{
  "url": "https://www.carrefour.fr/p/pois-chiches-bio-...-3560071421106",
  "boutons": [
    { "i": 7, "label": "Ajouter le produit Pois chiches Bio CARREFOUR BIO au panier" }
  ],
  "boutonPlus": 12,
  "dejaAuPanier": false
}
```

| Champ | Sens |
|---|---|
| `url` | URL courante, telle quelle |
| `boutons` | boutons dont l'`aria-label` commence par `Ajouter le produit`. `i` est l'index dans `document.querySelectorAll('button')` |
| `boutonPlus` | index du bouton d'incrément de quantité, ou `null` |
| `dejaAuPanier` | vrai si un sélecteur de quantité est présent — signe que le produit y est déjà |

**`i` est un index global**, pas une position dans `boutons`. L'app renvoie cet
index tel quel, l'extension clique `querySelectorAll('button')[i]`.

### Réponse

```json
{ "action": "click", "index": 7, "apres": "suivant", "message": "Pois chiches Bio",
  "etat": { "actif": true, "i": 3, "total": 11, "ok": 2, "deja": 1, "rates": [] } }
```

| `action` | Champs | Comportement attendu |
|---|---|---|
| `goto` | `url` | naviguer ; le script repartira au chargement |
| `click` | `index`, `apres` | cliquer, puis redemander si `apres = "suivant"` |
| `idle` | — | aucun run en cours, ne rien faire |
| `done` | `resume`, `rates` | run terminé |

`etat` accompagne toute réponse, pour l'affichage.

---

## Autres routes

| Route | Rôle |
|---|---|
| `GET /agent/etat` | état courant |
| `POST /agent/start` | `{mode: "manquants"｜"tout"}` |
| `POST /agent/stop` | interrompt |
| `POST /agent/reset` | oublie ce qui a été ajouté |
| `GET /api/panier` | la liste |
| `GET /api/faits` | URLs déjà mises au panier |

---

## Règles de compatibilité

**L'app ne suppose rien du DOM.** Elle ne connaît que ce que l'instantané
contient. Ajouter un sélecteur ne demande donc *pas* de nouvelle extension.

**Ajouter un champ optionnel à l'instantané n'est pas cassant** — une app plus
récente peut l'ignorer si absent.

**Est cassant, et impose v2 :** changer le sens de `i`, retirer un champ, ajouter
une `action` que les extensions déployées ne savent pas exécuter.

**Face à une action inconnue, l'extension s'arrête** plutôt que d'improviser.

---

## Ce qui vit où

| | Dépôt |
|---|---|
| Machine à états, sélection du bouton, quantités, doublons | [`api`](https://github.com/opengrocer/api) |
| Lecture du DOM, clic, navigation | [`extension`](https://github.com/opengrocer/extension) |
| Scraping catalogue, parseurs de tickets | [`core`](https://github.com/opengrocer/core) |
| Interface, composition de la liste | [`website`](https://github.com/opengrocer/website) |
