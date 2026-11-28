# Kristal Hospital Ops

Corpus documentaire francophone des procédures hospitalières. La version 1.0.0 contient huit parcours documentaires, treize références et neuf PDF épinglés. Le volet québécois de triage contient une carte partielle des étapes et embranchements du guide de l’OIIQ et du CMQ. Les autres parcours indexent les sections et organigrammes chez leurs éditeurs.

Le dépôt s’installe dans `Kristal\Local\Kristal-HospitalOps`. Le corpus s’édite dans Local. Le dossier Public reçoit les versions publiées selon le processus de l’écosystème.

## Démarrage Windows

Extraire le ZIP dans le dossier `Kristal`. Depuis `Local\Kristal-HospitalOps`, avec Python 3.11 ou plus récent.

```powershell
py -3 .\tools\hospital_ops.py check
py -3 .\tools\hospital_ops.py list
py -3 .\tools\hospital_ops.py build
py -3 .\tools\kristal.py check .
```

Pour récupérer les copies chez les éditeurs et vérifier le catalogue médical existant selon les chemins établis dans MediKristal.

```powershell
$media = 'C:\mycode\Kristal\MediKristal\MediKristal-Donnees'
$sources = 'C:\mycode\Kristal\MediKristal\HospitalOps-Donnees'
py -3 .\tools\sources_local.py --data $sources --medical-data $media
```

Un téléchargement dont l’empreinte a changé est conservé pour revue. Le catalogue retient l’édition épinglée. `--inventory-only` ouvre l’index en lecture seule sans téléchargement. Le corpus n’inclut aucun PDF ni base médicale.

## Parcours de lecture

- [Périmètre et couverture](docs/00_INTENT_AND_SCOPE.md)
- [Frontières avec MediKristal](docs/01_SEMANTIC_BOUNDARY.md)
- [Modèle natif](docs/02_NATIVE_MODEL.md)
- [Provenance et revue](docs/03_EPISTEMIC_MODEL.md)
- [Canon et dérivés](docs/04_CANONICAL_DERIVED.md)
- [Rechercher un parcours et lire sa source](docs/05_ORIENTATIONS.md)
- [Alignement et vérifications](docs/06_VALIDATION.md)
- [Flux Local vers Public](docs/07_HOSTING_AND_PUBLICATION.md)

La version 1.0.0 est documentaire. L’emploi dans un moteur de décision requiert une transcription complète, une vérification du droit d’usage et la validation du responsable de chaque protocole.
