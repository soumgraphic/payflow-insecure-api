# Trame de travail

> Ce que j'ai fait, **dans l'ordre chronologique**, et pourquoi.
> **📌 DECISIONS** signale une information à reprendre dans `DECISIONS.md` (détail dans `doc/decision.md`, organisé par section).
> Ne jamais coller la valeur d'un secret ici.

## Où trouver quoi, par section de DECISIONS.md

| Section | Sujet | Actions de la trame |
|---|---|---|
| 1 | Secrets | 16 à 21 |
| 2 | Faux positif SAST | 22 |
| 3 | CVE transitive et reachability | 3, 8, 10 |
| 4 | Docker avant / après | 11, 12 |
| 5 | Triage réel / mock | 4, 23 |
| Aucune | IaC (oral uniquement) | 14, 15 |

## Chantiers C1, C2, C6 (membre A, purge faite par B)

| # | Action | Chantier | État | 📌 |
|---|---|---|---|---|
| 16 | Inventaire des secrets et scan Gitleaks **avant** purge | C1 | Fait : 5 fuites | Section 1 |
| 17 | Purge avec `git-filter-repo`, vérification, force-push | C1 | Fait | Section 1 |
| 18 | `app/config.py` en `os.getenv` | C1 | À faire | Section 1 |
| 19 | Allowlist `.gitleaks.toml` | C1 | À faire | Section 1 |
| 20 | Workflows `gitleaks.yml` et `trufflehog.yml` | C1 | À faire | |
| 21 | Preuve TruffleHog live, puis révocation | C1 | À faire | Section 1 |
| 22 | SAST : 3 corrections, faux positif, `semgrep.yml` | C2 | À faire | Section 2 |
| 23 | `prioritize.py` et rapport P0-P4 | C6 | À faire | Section 5 |

## Chantiers C3, C4, C5

| # | Action | Chantier | État | 📌 |
|---|---|---|---|---|
| 1 | Répartition du travail | Organisation | Fait | |
| 2 | Installation de Trivy | C3 | Fait | |
| 3 | Scan initial, lecture à l'écran | C3 | Fait | Section 3 |
| 4 | Export JSON du scan initial | C3, C6 | Fait | Section 5 |
| 5 | Copie de secours hors du dépôt | C3 | Fait | |
| 6 | Re-clone après la purge | Organisation | Fait : `payflow-propre` | |
| 7 | Commit du rapport initial | C3, C6 | Fait : `73fc0b4` | |
| 8 | Mise à jour de `requirements.txt` | C3 | Fait : 28 CVE → 0 | Section 3 |
| 9 | Workflow `trivy-fs.yml` | C3 | À faire | |
| 10 | Analyse de reachability | C3 | Commencée | Section 3 |
| 11 | Mesure de l'image Docker d'origine | C4 | À faire | Section 4 |
| 12 | `Dockerfile` durci et `.dockerignore` | C4 | À faire | Section 4 |
| 13 | Workflow `trivy-image.yml` | C4 | À faire | |
| 14 | Correction de `infra/` | C5 | À faire | |
| 15 | Workflow `checkov.yml` | C5 | À faire | |

---

## 13/12/2026

### 1. Répartition du travail
- **Fait :** A prend C1, C2 et C6. B prend C3, C4 et C5.
- **Pourquoi :** nous travaillons sur des fichiers différents, donc peu de risques de conflits.
- **Règle :** A purge l'historique seul. Je ne pousse rien avant son signal, car la purge réécrit tous les commits.

### 2. Installation de Trivy
- **Version :** 0.77.0, base de vulnérabilités du 13/12/2026.
- **Rôle :** comparer les versions de nos dépendances à une base de CVE connues (SCA).

### 3. Scan initial, avant toute correction
- **Commande :** `trivy fs --scanners vuln .`
- **Résultat :** 28 CVE dans `requirements.txt` : 0 CRITICAL, 12 HIGH, 13 MEDIUM, 3 LOW. Toutes ont un correctif.
- **Les plus touchés :** `urllib3` (10, dont 7 HIGH) et `python-multipart` (9, dont 5 HIGH).
- **Compris :** Trivy dit qu'un composant vulnérable est présent, pas qu'il est exploitable chez nous.

> **📌 DECISIONS, section 3**
> - `starlette` n'apparaît pas dans le scan : elle est installée par `fastapi`, mais n'est pas écrite dans `requirements.txt`. C'est notre exemple de dépendance **transitive**.
> - `requests` est signalée, alors qu'aucun fichier de `app/` ne l'importe : présence ne veut pas dire atteignabilité.

### 4. Export JSON du scan initial
- **Commande :** `trivy fs --scanners vuln --format json --output triage/trivy_initial_report.json .`
- **Résultat :** les mêmes 28 CVE, dans un fichier lisible par un programme.
- **Pourquoi maintenant :** après la mise à jour de `requirements.txt`, ces failles n'apparaîtront plus. C6 a besoin de l'état initial.

> **📌 DECISIONS, section 5**
> - Avec les valeurs par défaut du script, on attend 0 P0, 0 P1, 12 P2 et 16 P3 (calcul manuel, à confirmer par le script).
> - Trivy ne fournit ni contexte de l'actif, ni statut CISA KEV, ni reachability.

### 5. Copie de secours
- **Commande :** `Copy-Item triage/trivy_initial_report.json "$HOME\Documents\trivy_initial_report.json"`
- **Résultat :** rapport et dossier `doc` copiés dans `Documents`, contenu identique vérifié.
- **Pourquoi :** le fichier n'est pas commité, il sera donc absent du nouveau clone. Copier aussi le dossier `doc`.

---

### 16. Inventaire des secrets avant la purge
- **Organisation :** je reste membre B (C3, C4, C5). J'ai seulement fait la purge à la place de A, pour débloquer la suite.
- **Trouvé, fichier `.env` :** ajouté au commit `2a17b1d`, supprimé au commit `936bd97`, toujours lisible dans l'historique. Il contient des identifiants AWS, une clé Stripe, une clé Anthropic factice et une URL de base de données.
- **Trouvé, fichier `app/config.py` :** deux secrets en dur, présents depuis le commit `5ec73e6`.
- **À conserver :** la clé factice de `tests/test_api.py`, qui sera traitée par l'allowlist.

> **📌 DECISIONS, section 1 :** fichiers et commits concernés. Supprimer un fichier dans un nouveau commit ne l'efface pas de l'historique.

---

### 16 bis. Scan Gitleaks avant la purge
- **Commande :** `gitleaks git --log-opts="--all" --redact -v .`
- **Résultat :** 5 commits analysés, **5 fuites** : 2 dans `.env` (Anthropic, Stripe), 2 dans `app/config.py` (JWT, webhook Stripe), 1 dans `tests/test_api.py` (clé factice).
- **Non détectés :** les identifiants AWS et l'URL de base de données du `.env`. Un scanner peut rater un secret, d'où la relecture manuelle.
- **Décision :** supprimer `.env` de tout l'historique, remplacer les 2 valeurs de `app/config.py`, garder la clé de test (allowlist).

> **📌 DECISIONS, section 1 :** 5 fuites avant la purge, à comparer au résultat après.

---

### 17. Purge de l'historique
- **Préparation :** clone neuf `payflow-propre`, liste des 2 secrets de `app/config.py` hors du dépôt.
- **Commande :** `py -m git_filter_repo --path .env --invert-paths --replace-text <liste>`
- **Résultat :** 5 commits avant, 4 après. Le commit qui ajoutait seulement `.env` a disparu, les suivants ont un nouvel identifiant.
- **Vérification :** Gitleaks passe de 5 fuites à 1 (la clé factice de test). `git log --all -- .env` n'affiche rien.
- **Force-push :** `main` passe de `0f2413f` à `da9316d` sur GitHub, avec `--force-with-lease` pour ne pas écraser un push du binôme. Liste des secrets supprimée ensuite.
- **Pourquoi pas `git rm` :** il retire le fichier du prochain commit, mais pas des anciens.

> **📌 DECISIONS, section 1 :** commande de purge, 5 fuites avant, 1 après (clé de test, future allowlist).

---

### 8 (début). Découverte de la dépendance transitive `starlette`
- **Commandes :** installation des anciennes versions dans `.venv`, puis `pip show starlette`.
- **Résultat :** `starlette 0.35.1`, `Required-by: fastapi`. Je ne l'ai pas demandée, c'est `fastapi` qui l'installe.
- **Image pour retenir :** `fastapi` est la voiture que je choisis, `starlette` est le moteur livré avec.
- **Pourquoi Trivy ne la voyait pas :** `trivy fs` lit ici seulement les paquets écrits dans `requirements.txt`.
- **Problème :** `fastapi 0.109.0` n'accepte que `starlette` 0.35.x, alors que la CVE-2024-47874 est corrigée en 0.40.0.
- **Solution :** monter `fastapi`, et écrire `starlette` dans `requirements.txt` pour que Trivy la surveille.

> **📌 DECISIONS, section 3 :** exemple concret de dépendance transitive, avec la contrainte de version qui oblige à monter la dépendance directe.

---

### 8 (fin). Mise à jour des dépendances
- **Méthode :** tests avant, changement des versions, installation, tests après, nouveau scan.
- **Tests :** 6 sur 6 avant, 6 sur 6 après.
- **Trivy :** 28 CVE avant, **0 après**.
- **Point clé :** `fastapi` (0.168.0) et `starlette` (1.10.0) ont été montées ensemble.
- **`.trivyignore` :** inutile, toutes les CVE ont été corrigées.

> **📌 DECISIONS, section 3 :** 28 CVE avant, 0 après, sans régression des tests.

---

## Étapes suivantes : ce qu'il faudra noter

### 10. Analyse de reachability
- Fonction vulnérable selon l'avis officiel, recherche dans notre code, vérification du framework.

> **📌 DECISIONS, section 3 :** conclusion « atteignable » ou « non atteignable », avec la preuve.

### 11. Mesure de l'image d'origine
**Avant** de modifier le `Dockerfile` : taille, utilisateur, outils présents, CVE HIGH et CRITICAL.

> **📌 DECISIONS, section 4 :** colonne « avant » du tableau.

### 12. Image durcie
- Mêmes mesures, choix de l'image finale et raison.

> **📌 DECISIONS, section 4 :** colonne « après », preuve du non-root et de l'absence de shell.

### 14. Correction de l'IaC
- Nombre d'échecs Checkov avant / après, exceptions `checkov:skip`.
- Aucune section de `DECISIONS.md` n'est demandée pour C5 : notes utiles pour l'oral.

---

## Modèle pour une nouvelle entrée

```markdown
### N. Titre de l'action
- **Commande / fichier :**
- **Résultat :**
- **Pourquoi :**
- **Problème rencontré et solution :**

> **📌 DECISIONS, section X :**
```
