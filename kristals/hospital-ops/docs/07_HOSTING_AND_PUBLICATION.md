# Local vers Public

1. Acquérir les sources officielles et préparer le canon dans `Kristal\Local\Kristal-HospitalOps`.
2. Valider la structure, faire la revue des droits de diffusion de la version et qualifier le build exact.
3. Générer une prévisualisation bibliographique hors Local avec `python tools/hospital_ops.py stage-public-preview --output CHEMIN_NEUF`. Elle comprend une projection JSON et un manifeste avec le SHA-256. L’archive livre un exemple séparé sous `Previsualisation-Public`.
4. Pour une publication future, appliquer le flux autorisé de Manager et GitHub Setup/Bootstrap. La cible locale est `Kristal\Public\Kristal-HospitalOps`. La publication immuable et l’activation utilisent leurs preuves et décisions propres.

La prévisualisation contient titres, éditeurs, versions et URL publiques. Les originaux, les notes de revue, les règles locales, les données médicales et toute pièce privée restent dans leurs espaces propriétaires.
