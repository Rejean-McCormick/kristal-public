# Alignement et validation

| Snapshot | Vérification visée |
| --- | --- |
| Arketype 1.6.0 | Le Kit a résolu ARK-04 et PRF-17 dans le catalogue joint. |
| Authoring Kit 4.0.0-draft.4 | Initialisation procédurale, enregistrement du canon, build v9 et inventaire de lecture frais. |
| Framework 11.0.0-draft.4 | Les 13 fichiers épinglés ont été vérifiés sur la copie jointe. Le corpus utilise le contrat d’état v9. |
| Integration Pack 0.3.0-alpha.1 | L’empreinte du verrou Framework correspond à celle du Kit. Le contrôle de prérequis v11 est indépendant du format v9 du corpus. |
| Kristalizer | Précontrôle avec le Kit externe et reconnaissance du dossier Local par le scan. La migration sémantique v11 reste une opération distincte. |
| KristalDiag 1.0.0-alpha.4 | Qualification indépendante de la lecture d’état et du build v9. |

Voir `validation/evidence.json` pour les résultats. Pour répéter le contrôle documentaire et le build depuis Local.

```text
python tools/hospital_ops.py check
python tools/kristal.py check .
python -m unittest discover -s tests
python tools/hospital_ops.py build
python tools/kristal.py audit-discovery . --require-fresh
kristaldiag conform build/v9 --profile V9-State-Reader
kristaldiag conform build/v9 --profile V9-Builder
```

La qualification technique couvre structure, provenance référentielle et engagement. La validation par les professionnels de l’établissement couvre la fidélité clinique et l’usage.
