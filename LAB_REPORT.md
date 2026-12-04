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

- Local branch:
- Local commit SHA:
- Local API test count:
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`):
- Actions run URL:
- `tests` job status:
- `docker-build` job status:
- Container smoke result or first failed CI step:

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer:

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`):
- Target URL:
- Tested commit SHA:
- Expected model version from Checkpoint 1:
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none):
- Smoke check result (`PASS` or `FAIL`):
- First error, if any:
- Earlier Render attempt, if switching to local (URL if available and reason for switching):

### Question 4 · Explanation

Answer:

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | | | | | | |
| `SHIFTED` | | | | | | |

- Final full test count:

### Question 5 · Explanation

Answer:
