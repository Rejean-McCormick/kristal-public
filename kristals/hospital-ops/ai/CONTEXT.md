# AI Context — Kristal Hospital Ops

This is a deterministic, derived orientation document for offline AI reading. It is not the canon.

- State ref: `urn:kristal:state:hospital-ops`
- State Logical Commitment: `sha256:b63ef283d0df19b53478ca065d7d1f73619ce843fbcb140a57ca8bf1768ac3cc`
- Workspace profile: `procedural`
- Native model: `hospitalops.procedural-reference`
- Canonical artifacts: `1`
- Sources: `13`
- External pinned references: `0`
- Materialization manifests: `0`
- Workspace-local materialization blobs: `0`

## Reading rule

Treat `canon/` and the exact `state/state-snapshot.json` as the semantic basis. Treat `ai/` as derived navigation. Use `sources/` for provenance. Materialization manifests describe physical representations and may point to local or external bytes without changing semantic identity. Do not require GitHub or any executable tool to read this package.

---

## Included orientation from `docs/00_INTENT_AND_SCOPE.md`

# Intention et périmètre

Hospital Ops consigne les procédures et parcours hospitaliers publiés, leur contexte, leurs branches documentées et leur provenance. La première version vise les références francophones utiles au contexte québécois. Elle comprend huit parcours de triage, d’investigation, de prise en charge et d’organisation. Sept indexent les sections de la source. Le triage québécois présente aussi une carte partielle des transitions décrites dans le guide.

Le catalogue couvre l’OIIQ et le CMQ, l’ÉTG, l’OMS, la Société canadienne de pédiatrie, le CHU Sainte-Justine, l’INESSS, Cœur + AVC, le Guide de gestion des urgences du Québec et NHS Pathways. Ces documents ont chacun un public, une portée et des statuts distincts.

---

## Included orientation from `docs/01_SEMANTIC_BOUNDARY.md`

# Frontière de responsabilité

| Propriétaire | Données et décisions |
| --- | --- |
| Hospital Ops | Catalogue, provenance, description des procédures, positions et décisions éditoriales. |
| Autorité de la source | Publication originale, portée, droits et mise à jour du document. |
| Établissement | Approche opérationnelle approuvée, habilitations et variantes locales. |
| MediKristal | Épisodes, observations, inférence, planifications et décisions liées au cas. |
| Laboratoire et services | Résultats, disponibilités, coûts, créneaux et reçus. |
| `MediKristal-Donnees` | Bases et index médicaux réutilisés en lecture seule. Les identifiants de concepts se résolvent par système, code et version. |

---

## Included orientation from `docs/02_NATIVE_MODEL.md`

# Modèle natif

L’artefact `urn:kristal:hospital-ops:procedural-reference` est enregistré dans `canon/state.index.json` au contrat `hospitalops.procedural-reference/1.0`. Le Kit calcule l’engagement JSON JCS. Chaque parcours a un identifiant stable, une portée, des références, des sections adressables et des notes de revue. Les transitions documentaires ont un nœud de départ, un nœud d’arrivée, une paraphrase de la condition dans le texte et un repère de provenance.

La classification d’auteur est **ARK-04**, `procedure-protocole`, avec le profil **PRF-17**, `operations-hopital`. La recette `operations-protocoles` sert de guide de conception. Le modèle conserve l’approche de PoliceOps où le corpus décrit la procédure et le système propriétaire journalise son exécution.

---

## Included orientation from `docs/03_EPISTEMIC_MODEL.md`

# Provenance et revue

Les références décrivent le document de l’éditeur. Chaque copie PDF correspond à un SHA-256 dans `sources/pdf-lock.json`. Le registre canonique relie ces références aux sections, figures et annexes. Toute URL web sans copie épinglée reste une référence à l’édition disponible chez l’éditeur.

Une revue enregistre séparément quatre faits. Le document a été obtenu. La description est fidèle à la source. Les droits permettent l’usage prévu. Le responsable du périmètre a approuvé l’application. Le premier fait est attesté par l’empreinte et le rapport d’acquisition des PDF. Les deux dernières décisions restent ouvertes dans ce lot.

Si deux guides divergent, conserver les deux sources, leurs champs d’application et la divergence. Exemple de distinction déjà modélisée dans le corpus : recommandation canadienne sur la fièvre du nourrisson et guide institutionnel de Sainte-Justine.

---

## Included orientation from `docs/04_CANONICAL_DERIVED.md`

# Canon, entrées et dérivés

Le dossier Local est l’autorité de rédaction. Le canon courant comprend un seul artefact versionné, `canon/operations/parcours.json`. Le catalogue de source externe et le verrou PDF servent à vérifier son lien aux éditeurs. Les PDF originaux sont conservés dans `HospitalOps-Donnees`. La référence clinique d’un document appartient à son éditeur et au responsable local.

`build/v9`, `derived` et `kristal.discovery.json` sont reproductibles. La prévisualisation de Public reprend l’identité de l’état compilé et une sélection de champs bibliographiques. Sa propre empreinte décrit le fichier projeté. Elle garde le même contenu source sans devenir un deuxième canon.
