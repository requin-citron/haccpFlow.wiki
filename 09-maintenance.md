# Tenir le wiki à jour

## Principe

La documentation fait partie de la définition de « terminé ». Un changement de
comportement, d'API, de schéma, de configuration ou de déploiement doit être
accompagné de la mise à jour de la page correspondante **dans le même
changement**.

Le code et les tests restent la source de vérité ; le wiki doit les décrire
fidèlement, pas anticiper des fonctionnalités non implémentées.

## Matrice changement → documentation

| Changement | Pages à mettre à jour |
| --- | --- |
| Nouvelle route API / nouveau payload | [04-api.md](04-api), page métier concernée, [README](Home) |
| Nouvelle règle métier | [03-domaines-metier.md](03-domaines-metier), [04-api.md](04-api) |
| Nouvelle table / colonne / migration | [05-base-de-donnees.md](05-base-de-donnees), [08-exploitation.md](08-exploitation) si sauvegarde impactée |
| Nouvelle variable d'environnement | [08-exploitation.md](08-exploitation), `.env.example`, `README.md` |
| Changement Docker / ports / volumes | [02-installation.md](02-installation), [08-exploitation.md](08-exploitation) |
| Nouvelle page ou nouveau flux frontend | [06-frontend.md](06-frontend), [03-domaines-metier.md](03-domaines-metier) |
| Changement du sous-système LaTeX | [07-modeles-latex.md](07-modeles-latex), [03-domaines-metier.md](03-domaines-metier), [08-exploitation.md](08-exploitation) |
| Nouvel export CSV | [03-domaines-metier.md](03-domaines-metier), [04-api.md](04-api), `scenario/README.md` |
| Changement de rôle / sécurité | [03-domaines-metier.md](03-domaines-metier), [04-api.md](04-api), [08-exploitation.md](08-exploitation) |
| Nouveau script de seed/vérification | [02-installation.md](02-installation), `scenario/README.md` |
| Nouvelle limite ou dette technique | [10-feuille-de-route.md](10-feuille-de-route) |
| Changement de la publication GitHub Wiki | Cette page, `.github/workflows/sync-wiki.yml`, `tools/sync-github-wiki.sh` |

## Checklist avant de terminer un changement

- [ ] La page principale du domaine est à jour.
- [ ] Les routes/payloads modifiés apparaissent dans [04-api.md](04-api).
- [ ] Les nouvelles variables d'environnement sont dans `.env.example` et
      [08-exploitation.md](08-exploitation).
- [ ] Les migrations sont listées dans [05-base-de-donnees.md](05-base-de-donnees).
- [ ] Les commandes de test/scénario sont toujours exactes.
- [ ] Les liens Markdown relatifs fonctionnent.
- [ ] Aucun secret, identifiant de tenant ou donnée personnelle n'est ajouté.
- [ ] La date de dernière revue de `doc/README.md` est mise à jour.

## Conventions de rédaction

- Rédiger en français ; garder les identifiants, chemins et codes d'API en
  anglais.
- Une page = un sujet ; éviter les doublons, préférer un lien.
- Documenter le comportement observable (routes, erreurs, règles), pas
  l'implémentation ligne par ligne.
- Les exemples de commandes doivent être copiables et ne jamais contenir de
  secret réel.
- Les chemins doivent être relatifs au dépôt ou absolus uniquement quand c'est
  nécessaire.
- Signaler explicitement les limites et les comportements non implémentés.

## Vérifier la cohérence

### Routes

Comparer l'inventaire OpenAPI et le tableau de [04-api.md](04-api) :

```sh
cd backend
SECRET_KEY=0123456789abcdef0123456789abcdef \
DATABASE_URL='postgresql+asyncpg://u:p@localhost/db' \
uv run python - <<'PY'
from app.main import create_app
for path, ops in sorted(create_app().openapi()["paths"].items()):
    print(path, ",".join(sorted(ops)))
PY
```

Le test `backend/tests/test_openapi.py` vérifie l'ensemble exact des chemins ;
il doit être mis à jour à chaque ajout/suppression de route.

`backend/tests/test_docs.py` vérifie automatiquement :

- que chaque route OpenAPI apparaît dans [04-api.md](04-api) ;
- que tous les liens relatifs du wiki pointent vers un fichier existant ;
- que chaque page `doc/*.md` est listée dans l'index.

Lancer uniquement ce contrôle :

```sh
cd backend
uv run pytest tests/test_docs.py
```

### Variables d'environnement

```sh
rg -n '^[A-Z][A-Z0-9_]+=' .env.example
rg -n 'Settings|Field\(' backend/app/config.py
```

Vérifier que chaque variable utile est documentée et transmise par
`docker-compose.yml` si elle doit l'être.

### Liens et pages

- Partir de `doc/README.md` et suivre les liens.
- Vérifier que chaque page listée existe.
- Vérifier que les pages ajoutées sont référencées dans l'index.

## Ajouter une page

1. Créer un fichier `doc/NN-sujet.md` avec un titre `#`.
2. L'ajouter au tableau de `doc/README.md`.
3. Ajouter les liens croisés depuis les pages voisines.
4. Vérifier les exemples et les chemins.
5. Mettre à jour la date de revue.

## Publier sur le GitHub Wiki

`doc/` est la source de vérité. Le Wiki GitHub est un dépôt Git séparé,
`<repo>.wiki.git`, et ne peut pas pointer directement vers `doc/`.

### Mise en place initiale

1. Activer le Wiki dans **Settings → General → Features → Wikis**.
2. Créer une première page depuis l'onglet Wiki pour initialiser le dépôt Git
   du wiki.
3. Créer un token GitHub **classique** avec le scope `repo`.
4. L'ajouter comme secret Actions `WIKI_TOKEN` dans le dépôt principal.

Le `GITHUB_TOKEN` fourni par défaut aux Actions ne peut pas pousser vers le
dépôt wiki ; un PAT est nécessaire.

### Synchronisation automatique

Le workflow [`.github/workflows/sync-wiki.yml`](https://github.com/requin-citron/haccpFlow/blob/main/.github/workflows/sync-wiki.yml)
se déclenche sur un push vers `main` lorsque `doc/`, `tools/` ou le workflow
change. Il clone le wiki, appelle `tools/sync-github-wiki.sh`, commit et pousse
sur la branche du wiki (`master` en général).

Il peut aussi être lancé manuellement depuis l'onglet **Actions**.

### Synchronisation manuelle

```sh
git clone git@github.com:requin-citron/haccpFlow.wiki.git ../haccpFlow.wiki
./tools/sync-github-wiki.sh ../haccpFlow.wiki --commit --push
```

Pour un wiki déjà cloné :

```sh
git -C ../haccpFlow.wiki pull
./tools/sync-github-wiki.sh ../haccpFlow.wiki --commit --push
```

Le script :

- copie `doc/README.md` en `Home.md` ;
- copie toutes les pages `doc/NN-*.md` à la racine du wiki ;
- réécrit les liens `./NN-page.md` en liens de pages wiki ;
- transforme les liens vers le dépôt principal en URLs GitHub ;
- génère `_Sidebar.md` depuis `tools/wiki-sidebar.md` ;
- supprime les autres pages `.md` du wiki, sauf `_Sidebar.md` et `_Footer.md`.

Ne pas éditer les pages directement dans le wiki : elles seraient écrasées à la
prochaine synchronisation.

### Diagnostic

| Symptôme | Cause probable |
| --- | --- |
| `WIKI_TOKEN` manquant | Secret Actions non créé. |
| `Wiki introuvable` | Wiki jamais initialisé : créer une première page. |
| Push refusé | PAT sans scope `repo` ou expiré. |
| Pages absentes | Le workflow ne s'est pas déclenché : lancer `workflow_dispatch` ou vérifier le chemin modifié. |

## Revue périodique

Lors d'une revue de documentation :

- relire les pages touchées depuis la dernière revue ;
- vérifier les versions (Next, React, PostgreSQL, TeX Live) ;
- vérifier les limites connues et la feuille de route ;
- supprimer ou corriger les informations devenues fausses ;
- mettre à jour « Dernière revue » dans `doc/README.md`.
