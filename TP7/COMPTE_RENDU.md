# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** …  ·  **Membres :** Ayoub BELOUANAS  ·  **Date :** 30/11/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

-> Dans le dossier .github

Dernière ligne de `python -m pytest` après la mise en place :

```
8 failed, 42 passed, 4 warnings in 31.94s
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
test:
    runs-on: ubuntu-latest             # une machine Linux neuve, prêtée par GitHub
    steps:
      - uses: actions/checkout@v5      # 1. récupérer le code du commit
      - uses: actions/setup-python@v6  # 2. installer Python, comme sur nos PC
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TP7/requirements.txt
      # TODO sprint 1 : une ligne « - run: ... » par commande, dans cet ordre
      - run: pip install -r requirements.txt
      - run: pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset
      - run: python -m maintai.train
      - run: python -m pytest
      
      - uses: actions/upload-artifact@v6       # 7. le modèle produit, téléchargeable depuis la page du run
        with:
          name: maintai-modele
          path: |
            TP7/models/
            TP7/data/sensors.csv


image:
    # TODO sprint 1 : ce job ne doit démarrer que si le job test est vert (needs)
    needs: test
    runs-on: ubuntu-latest
    # TODO sprint 1 : permissions : lire le code (contents), écrire les paquets (packages)
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        # TODO sprint 1 : seulement pour un tag v* (condition if: sur github.ref)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

Le premier run de la pull request :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | https://github.com/ayoubbelouanas/maintai/actions/runs/46403295246/job/141795027933#step:9:161 |
| durée | 1m29s |
| étape en échec | Run python -m pytest |
| étapes et job « skipped » | Run actions/upload-artifact@v6 Post Run actions/setup-python@v6|
| tests en échec (journal de l'étape rouge) | test_monitoring.py |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

-> Aucun nouveau run du workflow n’apparaît dans l’onglet Actions. GitHub ne recherche les workflows que dans .github/workflows/ à la racine du dépôt ; placé dans TP/TP7/.github/workflows/, ci.yml est ignoré.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

-> Une pull request rouge signifie qu’au moins une vérification automatique a échoué. La fusionner intégrerait donc dans main un changement qui n’a pas passé les contrôles, avec un risque de casser l’application ou la livraison ; il faut corriger l’échec et attendre que la CI soit verte avant de fusionner.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
(.venv) (base) sm@MacBookPro TP7 % docker compose logs api
api-1  | INFO:     Started server process [1]
api-1  | INFO:     Waiting for application startup.
api-1  | INFO:     Application startup complete.
api-1  | INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

Réponse de `GET /stats` après vos essais :

```
{"requests":0,"errors":0,"mean_latency_ms":0.0,"by_status":{}}
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --key ...` | temperature_c    écart  0.02 ok vibration_mm_s   écart  0.06 ok load_pct         écart  0.02 ok runtime_hours    écart  0.12 ok | Pas de dérive. |
| puis plus chauds | `simulate --key ... --hotter 15 --seed 2` | temperature_c    écart  0.50 DÉRIVE vibration_mm_s   écart  0.04 ok load_pct         écart  0.03 ok runtime_hours    écart  0.13 ok | Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin. |

Le run de la pull request après le sprint 2 : lien, durée, résultat.

-> https://github.com/ayoubbelouanas/maintai/actions/runs/46415777370/job/141837971006 

Durée : 1m 41s 

Résultat : Tout les test passent

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
ghcr.io/ayoubbelouanas/maintai:v0.5.0
```

Sur le PC de déploiement (prénom du membre : …), sortie de `docker compose ps` :

```
NAME           IMAGE                                   COMMAND                  SERVICE   CREATED              STATUS              PORTS
deploy-api-1   ghcr.io/ayoubbelouanas/maintai:v0.5.0   "uvicorn maintai.api…"   api       About a minute ago   Up About a minute   0.0.0.0:8000->8000/tcp
deploy-ui-1    ghcr.io/ayoubbelouanas/maintai:v0.5.0   "python -m streamlit…"   ui        About a minute ago   Up About a minute   8000/tcp, 0.0.0.0:8501->8501/tcp
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://192.168.1.2:8000/health` | {"status":"ok","model_loaded":true} |
| l'interface Streamlit | `http://192.168.1.2:8501` | Interface Graphique |
| `simulate --url ... --hotter 15` | `http://192.168.1.2:8000` | 50 relevés envoyés à http://192.168.1.2:8000 : 16 alertes |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
50 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  1.48   DÉRIVE
  vibration_mm_s   écart  0.06   ok
  load_pct         écart  0.02   ok
  runtime_hours    écart  0.12   ok
Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin.
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

-> Au déploiement, les 50 relevés du journal sont tous plus chauds que les données d’entraînement : l’écart mesuré pour temperature_c est donc de 1,48 écart-type. Au sprint 2, les relevés chauds étaient mélangés à des relevés normaux précédemment envoyés, ce qui réduisait l’écart moyen observé.

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | | | |
| version 2 | | | |
| retour arrière | | | |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

…

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Une page au plus. Complétez le tableau avec la démonstration et vos lectures.

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | | | |
| Ce qu'il faut installer ou payer | | | |
| Suivi des expériences | | | |
| Pipeline d'entraînement planifié | | | |
| Mise en service du modèle | | | |
| Surveillance | | | |
| Quand ça vaut la complexité | | | |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

…

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumez en deux phrases :

…

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   …
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   …
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   …
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   …

## 8. Le rendu Git

- Lien de la pull request : …
- La CI est verte sur la pull request : oui / non
- Le tag `tp7` existe sur GitHub : oui / non
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? oui / non

## 9. Ce qui reste flou

…
