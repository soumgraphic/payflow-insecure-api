# Commandes importantes par chantier

> Les commandes qui aident à **comprendre le projet** : scans, vérifications, purge.
> Les installations et le Git courant n'y sont pas.
> Résultats détaillés : `doc/trame.md`.

## C1 : Secrets

**Chercher des secrets dans tout l'historique**
```powershell
gitleaks git --log-opts="--all" --redact -v .
```
- `--log-opts="--all"` : toutes les branches et tous leurs commits.
- `--redact` : masque les secrets à l'écran.
- Résultat : **5 fuites avant** la purge, **1 après** (la clé factice de test).

**Purger l'historique**
```powershell
py -m git_filter_repo --path .env --invert-paths --replace-text <liste-des-secrets>
```
- `--path .env --invert-paths` : garde tout sauf `.env`.
- `--replace-text` : remplace les secrets listés par `REMOVED` dans tous les commits.
- Résultat : 5 commits avant, 4 après, avec de nouveaux identifiants.

**Vérifier qu'un fichier a disparu de l'historique**
```powershell
git log --all --oneline -- .env
```
- Aucun affichage : `.env` n'existe dans aucun commit.

**Remplacer l'historique sur GitHub**
```powershell
git push --force-with-lease=main:<ancien-commit> -u origin main
```
- Force le remplacement, sauf si quelqu'un a poussé entre-temps.

## C2 : SAST

Aucune commande utilisée pour l'instant.

## C3 : Dépendances (SCA)

**Scanner les dépendances, lecture à l'écran**
```powershell
trivy fs --scanners vuln .
```
- `fs` : analyse les fichiers du projet, ici `requirements.txt`.
- `--scanners vuln` : seulement les CVE, pas les secrets.
- Résultat : **28 CVE avant** correction (12 HIGH), **0 après**.

**Enregistrer le rapport initial pour C6**
```powershell
trivy fs --scanners vuln --format json --output triage/trivy_initial_report.json .
```
- Même scan, mais dans un fichier que `prioritize.py` peut lire.
- À ne pas relancer après correction : le rapport initial serait écrasé.

**Savoir qui a installé un paquet (directe ou transitive)**
```powershell
.venv\Scripts\python -m pip show starlette
```
- `Required-by: fastapi` : `starlette` est transitive, amenée par `fastapi`.

**Vérifier que l'application marche toujours**
```powershell
$env:PAYFLOW_DB_PATH="$env:TEMP\payflow.db"
.venv\Scripts\python -m pytest -v
```
- À lancer avant et après chaque mise à jour.
- La première ligne sert sous Windows, où le dossier `/tmp` par défaut n'existe pas.

## C4 : Conteneur

Aucune commande utilisée pour l'instant.

## C5 : IaC

Aucune commande utilisée pour l'instant.

## C6 : Priorisation

Aucune commande utilisée pour l'instant.
