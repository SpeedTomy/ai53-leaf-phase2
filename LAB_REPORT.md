# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: <https://github.com/SpeedTomy/ai53-leaf-phase2>
- Expected model version: `phase1-reference-v1`
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy`
- First pushed commit SHA: `1622151a5afbb0f9710e00f1960b6815f47d0660`

### Question 1 · Explanation

Answer: La version du modèle (`phase1-reference-v1`, inscrite dans les métadonnées du fichier ONNX) identifie l'artefact entraîné : les poids produits par l'entraînement de la Phase 1, avec ses trois classes dans un ordre fixé. Elle ne change que lorsqu'un nouveau modèle est livré.

Le SHA Git identifie un instantané exact de tous les fichiers suivis par le dépôt à ce moment : code de l'API, tests, configuration, Dockerfile et fichier du modèle. Modifier un seul de ces fichiers produit un autre SHA.

Les deux identifiants sont complémentaires : le code peut évoluer sans changer de modèle, et inversement. Ensemble, ils indiquent précisément ce qui est en service.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: 7 passed
- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction):

```json
{"label":"angular_leaf_spot","confidence":0.5016347169876099,"model_version":"phase1-reference-v1"}
```

La version renvoyée correspond à celle du Checkpoint 1.

### Question 2 · Explanation

Answer: `/health` vérifie seulement que le processus répond : le serveur est vivant. `/ready` vérifie en plus que le modèle a été chargé au démarrage, avec un fichier présent et des métadonnées de version et de classes valides, puis renvoie cette version. Si le chargement a échoué, `/ready` répond 503 alors que `/health` répond toujours 200 : le service est vivant mais pas prêt à prédire, ce que vérifie le test `test_missing_model_keeps_service_live_but_unready`.

La version du modèle figure dans chaque réponse pour savoir quel modèle a produit chaque prédiction. Cela permet de tracer les résultats dans les journaux, de comparer deux versions, de revenir en arrière si une version pose problème, et de vérifier après un déploiement que c'est bien la version attendue qui répond.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: `main`
- Local commit SHA: `aa4c508c7de1549795109bde69c92acf95469277`
- Local API test count: 7 passed
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`): `main`
- Actions run URL: <https://github.com/SpeedTomy/ai53-leaf-phase2/actions/runs/47340908342>
- `tests` job status: `PASS`
- `docker-build` job status: `PASS`
- Container smoke result or first failed CI step:

```text
PASS GET /ready (model_version=phase1-reference-v1)
PASS GET /health
PASS POST /predict (label=angular_leaf_spot, model_version=phase1-reference-v1)
```

Pull request : <https://github.com/SpeedTomy/ai53-leaf-phase2/pull/1>, dont les deux jobs étaient déjà au vert avant la fusion.

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer: `needs: tests` impose un ordre et une condition : le job `docker-build` ne démarre que si le job `tests` a réussi. Si un test échoue, la construction de l'image est ignorée (`SKIPPED`), et on ne produit donc jamais d'image à partir d'un code qui ne passe pas ses tests.

Le run de la pull request teste une fusion d'essai de la branche avec l'état de `main` à ce moment-là. Après la fusion, `main` pointe vers un nouveau commit, le commit de fusion, avec un autre SHA. D'autres changements auraient aussi pu arriver sur `main` entre-temps. C'est ce commit exact qui sera livré, donc c'est son propre run qu'il faut vérifier, pour que la version déployée soit celle validée par la CI.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): `LOCAL`
- Target URL: <http://127.0.0.1:8000>
- Tested commit SHA: `aa4c508c7de1549795109bde69c92acf95469277` (identique au Checkpoint 3, `git status --short` vide)
- Expected model version from Checkpoint 1: `phase1-reference-v1`
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): `phase1-reference-v1`
- Smoke check result (`PASS` or `FAIL`): `PASS`
- First error, if any: aucune
- Earlier Render attempt, if switching to local (URL if available and reason for switching): aucune tentative Render ; la validation locale a été choisie directement.

```text
PASS GET /ready (model_version=phase1-reference-v1)
PASS GET /health
PASS POST /predict (label=angular_leaf_spot, model_version=phase1-reference-v1)
```

### Question 4 · Explanation

Answer: Non, je n'approuverais pas ce déploiement. Un `/health` à 200 prouve seulement que le serveur répond, pas qu'il sert le bon modèle. Une version inattendue signifie que les prédictions ne viennent pas du modèle validé au Checkpoint 1 : la livraison ne correspond pas à ce qui a été testé.

Je vérifierais d'abord ce qui est réellement déployé : la version renvoyée par `/ready` et le SHA du commit déployé, à comparer avec les Checkpoints 1 et 3. Les causes probables sont une mauvaise branche ou un ancien déploiement, une image construite à partir d'un autre commit, ou un fichier `model/bean-cnn.onnx` remplacé. Les journaux de démarrage aident à confirmer quel modèle a été chargé. Tant que la version ne correspond pas, je garderais en service la version précédente validée, en revenant en arrière si nécessaire.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574 | 0.47574189751633994 | K-S p_value | 0.8079631540901643 | 0.05 | NO DRIFT |
| `SHIFTED` | 0.4724440528104574 | 0.16466240836601304 | K-S p_value | 1.6911233892144742e-17 | 0.05 | DRIFT |

- Final full test count: 9 passed

### Question 5 · Explanation

Answer: Evidently compare les deux distributions de luminosité avec le test de Kolmogorov-Smirnov. Le score est une p-value : la probabilité d'observer un écart au moins aussi grand si les deux lots venaient de la même distribution. Une dérive est signalée lorsque cette p-value est inférieure ou égale au seuil de 0,05.

- **CURRENT** : p = 0,81, au-dessus de 0,05. Rien n'indique que la distribution a changé, ce que confirment des moyennes presque identiques (0,476 contre 0,472). Résultat : `NO DRIFT`. Aucune caractéristique n'est en dérive, donc 0 % des caractéristiques, sous le seuil de 0,5 du rapport HTML.
- **SHIFTED** : p ≈ 1,7 × 10⁻¹⁷, très en dessous de 0,05. Les photos sont environ trois fois plus sombres (moyenne 0,165 contre 0,472). Résultat : `DRIFT`. L'unique caractéristique étant en dérive, 100 % des caractéristiques le sont, au-dessus du seuil de 0,5.

Dans la réalité, une telle baisse de luminosité pourrait venir de photos prises en fin de journée, à l'ombre, sous un ciel couvert ou en intérieur. Elle pourrait aussi venir d'un nouvel appareil ou d'une application avec un autre réglage d'exposition, ou d'un changement dans la chaîne de traitement des images, par exemple une compression ou une conversion modifiée.

La dérive porte uniquement sur les entrées : elle montre que les photos ont changé, pas que le modèle se trompe davantage. Le modèle renvoie toujours une classe avec une confiance, même lorsqu'il a tort. Pour mesurer l'accuracy, il faut comparer ses prédictions aux vraies classes, donc disposer de photos récentes étiquetées par une personne compétente. Sans ces étiquettes, on sait que les données ont changé, mais pas si les performances ont baissé.
