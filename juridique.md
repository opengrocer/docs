# Cadre juridique

État des lieux au 31 juillet 2026, pour la France.

> **Ce document n'est pas un avis juridique.** Ce sont des textes, un arrêt et
> des constats. Avant toute mise en ligne publique, faire relire par un avocat en
> propriété intellectuelle.

---

## Ce que dit Carrefour

**`robots.txt`** — pour `User-agent: *`, seuls sont interdits :

```
/set-store   /get-store   /webview   /g   /b
```

**Ni `/s` (recherche), ni `/p/` (fiches produit)** — les chemins que nous
utilisons. Aucun `Crawl-delay`.

Ce n'est pas une autorisation, mais c'est la déclaration lisible par machine de
ce qu'ils ne veulent pas voir crawlé, et nos chemins n'y figurent pas.

**Les CGU**, elles, interdisent l'accès automatisé. Manquement contractuel — pas
pénal, mais opposable.

---

## Le risque réel : le droit sui generis

**Article L.342-1 du CPI.** Le producteur d'une base de données peut interdire
l'extraction et la réutilisation de « tout ou **partie substantielle** ».
Substantielle s'apprécie quantitativement *ou* qualitativement.

**Arrêt de référence : Cour de cassation, 15 octobre 2025, ADS4ALL.** Critère
retenu — le scraping devient illicite **dès lors qu'il est substitutif et affecte
l'investissement**.

Voir aussi Cass. 5 octobre 2022 (Leboncoin), sur la republication d'annonces.

**Le parasitisme peut se cumuler** à l'action en contrefaçon : profiter de
l'investissement d'autrui sans contrepartie.

**Point d'attention** : la directive vise explicitement **l'extraction répétée et
systématique de parties non substantielles** qui, cumulées, en constituent une
substantielle. Un relevé quotidien sur des milliers de produits pendant deux ans
relève de ce motif — c'est pourquoi le relevé centralisé a été abandonné.

---

## Pourquoi ce projet est du bon côté

**Il n'est pas substitutif — il est prescripteur.** L'utilisateur finit par
acheter chez l'enseigne, et probablement davantage. Le catalogue n'est pas
republié. Chaque requête est déclenchée par un utilisateur pour un produit qu'il
a demandé.

**Il est gratuit et libre.** La gratuité ne crée pas d'exception au droit sui
generis — il n'y en a pas pour le non-commercial — mais elle rend le critère
« affecte l'investissement » très difficile à établir, et rend une action peu
probable en pratique.

**Le scraping s'exécute chez l'utilisateur.** Il n'y a pas d'extracteur central,
donc pas de base construite par extraction. Chacun consulte ce qu'il pourrait
consulter à la main.

**Réserve honnête** : distribuer un outil permettant à l'utilisateur d'enfreindre
les CGU reste une exposition, moindre mais non nulle. C'est la position des
bloqueurs de publicité et de `yt-dlp`.

---

## Les tickets de caisse : un autre régime

**Le droit sui generis disparaît.** Un ticket est la trace de la transaction
entre l'utilisateur et le commerçant. Aucune extraction d'une base tierce.

**Mais le RGPD s'applique.** Un ticket est une donnée personnelle : habitudes
d'achat, magasin, horaires, carte de fidélité.

**Le piège de l'article 9.** Les achats alimentaires peuvent révéler la religion
(halal, casher) et la santé (sans gluten, produits diabétiques) — catégories
particulières, **consentement explicite** requis, distinct du consentement
ordinaire.

**La parade est architecturale** : couper le lien identifiant à l'ingestion.

```
ticket utilisateur  →  {date, magasin, libellé, prix, remise}
                       ✂ ici
                       ✗ pas de numéro de carte
                       ✗ pas de lien vers le compte
                       ✗ pas de composition du panier
```

Un relevé détaché n'est plus une donnée personnelle. Le panier reconstitué, si —
donc il **reste chez l'utilisateur**.

**Si l'on choisit malgré tout de stocker l'historique côté serveur**, il faut :
consentement explicite art. 9 dans une case distincte, politique de
confidentialité, registre des traitements (art. 30), endpoints fonctionnels pour
l'accès / la rectification / l'effacement / la portabilité, durée de
conservation appliquée, chiffrement au repos, et **notification de violation sous
72 h**. Pseudonymiser au repos réduit fortement l'impact d'une fuite et est
reconnu comme mesure d'atténuation.

---

## Règles de conduite

1. **Ne pas demander d'autorisation.** Elle ne sera pas accordée, et la demande crée un dossier.
2. **Rester prescripteur**, jamais substitutif.
3. **Respecter `robots.txt`** — facile, il ne nous vise pas.
4. **Ne pas republier le catalogue.**
5. **Cadence basse, backoff franc sur les 429.**
6. **Découpler la publication de l'historique** du reste du produit : c'est la brique la plus exposée.
7. **Ne jamais stocker le numéro de carte de fidélité**, présent sur les tickets. Règle de code, pas bonne intention.

---

## Ce qui arrive en pratique

Dans l'ordre : **blocage technique → mise en demeure → action**. Le contentieux
est le dernier recours et vise les acteurs visibles et commerciaux.

## Sources

- [robots.txt Carrefour](https://www.carrefour.fr/robots.txt)
- [Dalloz — consolidation du droit sui generis](https://dalloz.businesscomm.fr/nos-actualites-juridiques/la-consolidation-de-la-position-francaise-du-droit-sui-generis-enfin-une-limite-pour-le-scraping-de-donnees-ij)
- [CMS — arrêt Leboncoin](https://cms.law/fr/fra/news-information/arret-leboncoin-web-scraping-droit-sui-generis-sur-les-bases-de-donnees)
- [Haas Avocats — protection des bases de données](https://www.haas-avocats.com/propriete-intellectuelle/proteger-les-donnees-des-plateformes-par-le-droit-des-producteurs-de-base-de-donnees/)
