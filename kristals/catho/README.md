> **Mise à jour v11 (migration structurelle)** : [Guide de migration v11](docs/09_V11_SEMANTIC_MIGRATION.md). Nouveaux KQ/KP/KA/KS, dictionnaires multilingues, correspondances Wikidata sous revue. Les versions v8/v9 sont conservées et non réécrites.

# Kristal Catho — paquet organisé

Ce paquet regroupe le corpus canonique et les documents de stratégie dans une structure unique, sans numéro de version dans les noms de dossiers.

## Structure de l’espace de travail complet

- `knowledge-base/` — corpus canonique, source éditoriale, documentation, schémas et outils de validation.
- `project-strategy/` — stratégie interne, conception produit, matériel de diffusion et documents de livraison.
- `CLEANUP-REPORT.md` — résumé des opérations de consolidation et de validation.

Les numéros d’édition ou de format utiles à la compatibilité sont conservés uniquement dans les fichiers de métadonnées et le contenu documentaire.


## Extension figures catholiques (13 octobre 2026)

Le second artefact canonique `canon/domain/personnes-reconnaissances.json` fournit les 38 docteurs de l'Église, les 267 lignes de pontificats du Vatican (265 personnes uniques), ainsi que les répertoires de la Commission théologique internationale, de l'Académie pontificale de Saint-Thomas-d'Aquin et des prix Ratzinger. Les catégories sont explicites et **cumulables** ; chacune est accompagnée de sa source et éventuellement de son année/mandat/section. La religion ne se déduit pas du fait d'avoir été distingué par le Vatican. L'ancienne base doctrinale reste inchangée.

- [Personnes et reconnaissances](canon/domain/personnes-reconnaissances.json) pour consulter les catégories et leurs sources.
- [Méthode de validation](docs/06_VALIDATION.md) pour connaître la portée des contrôles.
- Dans l’espace de travail complet, `knowledge-base/exports/README-personnes.md` accompagne l’export `personnes-tags.csv`. Les outils `knowledge-base/tools/query_personnes.py` et `knowledge-base/tools/validate_people.py` permettent d’interroger et de vérifier ces données.

Cette édition est au stade `building` du framework : vérifications mécaniques effectuées, qualification indépendante non revendiquée.


## Semantic Links and offline graph reader (2026-10-15)

Six v9 Logical Artifacts are now registered. See [Semantic Links architecture and validation](docs/CATHO_SEMANTIC_LINKS_MEGA.md) for attributed Wikidata P50 claim pointers, 99 historic themes, institutional source connections, and explicitly unresolved identity research. The standalone offline explorer is `derived/catho-graph/explorer.html`. Skope itself is unchanged; this reader is derived and noncanonical.


## Compatibilité locale Kristal v10 — 16 octobre 2026

La v10 du Framework ajoute l'hébergement et le réseau ; le contenu sémantique de Catho reste un **état v9 à six artefacts**, sans changement d'identité ni des engagements. Cette archive restaure le dossier candidat `build/v9/`, met à jour l'outil local vers l'Authoring Kit 3.3.1 et régénère les métadonnées Discovery et la surface de lecture dérivée.

Pour le contrôle dans l’espace de travail complet : `python tools/kristal.py audit-discovery . --require-fresh`. Pour les étapes v10 qui nécessitent une autorisation humaine et une qualification indépendante, voir [Hébergement et publication](docs/07_HOSTING_AND_PUBLICATION.md). Aucun hébergement, publication ni activation v10 n'est revendiqué.
