# Brouillon de DECISIONS.md

> Document de travail. La version à rendre est `DECISIONS.md` à la racine : **1 page maximum**.
> `[ ]` = à faire ou à mesurer. `[x]` = établi.
> **Ne jamais écrire la valeur d'un secret ici**, même faux ou révoqué : Gitleaks scanne aussi ce fichier.

| Section | Responsable | État |
|---|---|---|
| 1. Secrets | A | À faire |
| 2. Faux positif SAST | A | Analyse prête, reste l'ID de règle |
| 3. CVE transitive et reachability | B | En cours |
| 4. Docker avant / après | B | À mesurer |
| 5. Triage Trivy réel / mock | A | Attend l'export Trivy de B |

---

## 1. Secrets (A)

- [x] Secrets en dur dans `app/config.py` : `JWT_SIGNING_KEY` et `STRIPE_WEBHOOK_SECRET`.
- [x] `.env` ajouté au commit `2a17b1d`, supprimé au commit `936bd97` : il reste lisible dans l'historique. (Ces identifiants de commit changeront après la purge.)
- [x] Gitleaks avant purge : 5 fuites (2 dans `.env`, 2 dans `app/config.py`, 1 clé factice dans `tests/test_api.py`).
- [x] Purge : `git filter-repo --path .env --invert-paths --replace-text <liste>`. Gitleaks après : 1 fuite, la clé factice. `.env` absent de tous les commits.
- [ ] Type de secret temporaire testé avec TruffleHog :
- [ ] Preuve de détection (`Verified`), date et heure :
- [ ] Révocation, date et heure :
- [ ] Nouveau scan à `0 verified` :
- [ ] Allowlist `.gitleaks.toml` limitée à la clé factice de `tests/test_api.py` :

**Idée à garder :** révoquer passe avant purger. La purge ne retire pas les copies déjà faites (clones, forks) ; seule la révocation rend le secret inutilisable.

## 2. Faux positif SAST (A)

- [x] Endpoint : `GET /invoices/{invoice_id}/etag`, dans `app/main.py`.
- [x] Alerte : utilisation de MD5.
- [ ] ID exact de la règle Semgrep :

**Analyse :**
- Source : `invoice_id`, fourni par l'utilisateur. La requête SQL est déjà paramétrée.
- MD5 reçoit des données lues en base (identifiant, montant, devise) et produit un ETag de cache HTTP.
- Il ne protège ni mot de passe, ni signature, ni intégrité : une collision aurait au pire un effet sur le cache.
- Le test `test_invoice_cache_etag_format` impose le MD5 exact, sur 32 caractères. Passer à SHA-256 casserait ce contrat.
- Décision : conserver MD5 et ajouter un `# nosemgrep` limité à cette règle, avec justification.

## 3. CVE transitive et reachability (B)

**Directe ou transitive :**
- Directe : `fastapi==0.109.0`, déclarée dans `requirements.txt`.
- Transitive : `starlette`, installée par `fastapi` et absente de `requirements.txt`.
- Cas particulier : `urllib3` est une dépendance de `requests`, mais elle est aussi épinglée dans `requirements.txt`.

**Scan initial, avant correction :**
- [x] Date : 13/12/2026, avec `trivy fs --scanners vuln .` Trivy 0.77.0.
- [x] 28 CVE dans `requirements.txt` : CRITICAL 0 / HIGH 12 / MEDIUM 13 / LOW 3, toutes avec un correctif disponible
- [x] Par paquet : `urllib3` 10 (7 HIGH), `python-multipart` 9 (5 HIGH), `jinja2` 5, `requests` 3, `pytest` 1
- [x] `starlette` est absente du résultat de `trivy fs` : seuls les paquets écrits dans `requirements.txt` sont analysés
- [x] Version installée : `starlette 0.35.1` (`pip show starlette` indique `Required-by: fastapi`).
- [x] En scannant tous les paquets installés : 7 CVE sur `starlette` (3 HIGH, 3 MEDIUM, 1 LOW), absentes du scan initial.
- [x] **Blocage :** `fastapi 0.109.0` exige `starlette >=0.35.0,<0.36.0`, alors que CVE-2024-47874 est corrigée en 0.40.0. On ne peut pas corriger `starlette` seule, il faut monter `fastapi`.
- [x] **Décision :** écrire `starlette` dans `requirements.txt` pour fixer une version saine et la rendre visible par Trivy.

**CVE étudiée (piste) : CVE-2024-47874, `starlette`, déni de service par formulaire multipart**
- [x] Version corrigée, d'après Trivy : 0.40.0
- [x] Aucun endpoint de `app/main.py` ne déclare `Form`, `File` ou `UploadFile`, et aucun n'appelle `request.form()`. Le seul POST reçoit du JSON.
- [ ] Vérifier dans l'avis officiel que la faille exige bien l'analyse d'un formulaire.
- [ ] Conclusion (atteignable ou non) :

**Autre exemple : `requests`**
- [x] Aucun fichier de `app/` ou de `tests/` ne l'importe.
- [ ] Vérifier qu'aucune autre dépendance installée ne l'utilise.

**Méthode :** identifier la fonction vulnérable dans l'avis, chercher les appels dans notre code, vérifier le framework et le serveur (leçon de Log4Shell), conclure avec une preuve, puis réévaluer à chaque changement (code drift).

**Corrections :**

| Paquet | Avant | Après | Raison |
|---|---|---|---|
| `fastapi` | 0.109.0 | 0.168.0 | Débloque `starlette` |
| `starlette` | 0.35.1 (non écrite) | 1.10.0 (écrite) | 7 CVE, dont 3 HIGH, invisibles au scan initial |
| `urllib3` | 1.26.16 | 2.8.0 | 10 CVE, dont 7 HIGH |
| `python-multipart` | 0.0.6 | 0.0.34 | 9 CVE, dont 5 HIGH |
| `requests` | 2.31.0 | 2.34.2 | 3 MEDIUM |
| `jinja2` | 3.1.2 | 3.1.6 | 5 MEDIUM |
| `pytest` | 8.0.0 | 9.2.0 | 1 MEDIUM, outil de test |
| `uvicorn`, `PyYAML`, `httpx` | 0.27.0, 6.0.1, 0.26.0 | 0.56.0, 6.0.4, 0.29.0 | Aucune CVE, mise à jour de cohérence |

- [x] `pytest` : 6 tests sur 6 avant et après la mise à jour.
- [x] Nouveau scan Trivy : **28 CVE avant, 0 après**.
- [x] Aucune exception : pas besoin de `.trivyignore`.

## 4. Docker avant / après (B)

Mesurer l'image d'origine **avant** de réécrire le `Dockerfile`.

| Mesure | Avant | Après |
|---|---|---|
| Image de base | `python:3.12` | |
| Taille (Mo) | | |
| Utilisateur (UID) | root (0) | |
| Shell / curl / wget / nc / vim | Oui | |
| CVE HIGH | | |
| CVE CRITICAL | | |

- [ ] Image finale choisie (Distroless ou slim) et raison :
- [ ] Preuve de l'absence de shell :
- [ ] Preuve de l'exécution en non-root :

**Points d'attention :** `distroless/python3-debian12` fournit Python 3.11, alors que la CI utilise 3.12. La base SQLite est écrite dans `/tmp`, qui doit rester inscriptible.

## 5. Triage Trivy réel / mock (A)

Score = Contexte (1-3) x Sévérité (1-3) x Exploitabilité (0-3)

| Priorité | Mock (calcul manuel, à confirmer par le script) | Trivy réel |
|---|---|---|
| P0 | 2 | 0 |
| P1 | 2 | 0 |
| P2 | 2 | 12 (HIGH : 3 x 2 x 1 = 6) |
| P3 | 3 | 16 (MEDIUM et LOW : 3 x 1 x 1 = 3) |
| P4 | 3 | 0 |

- CVSS 10.0 non atteignable (`xz-utils`) : 3 x 3 x 0 = 0, donc P4.
- HIGH exposée et marquée KEV dans le mock (`starlette`) : 3 x 2 x 3 = 18, donc P0.
- Chiffres Trivy réel : calcul manuel avec les valeurs par défaut du script (actif exposé, aucun exploit connu), à confirmer par le script.
- Les sévérités diffèrent aussi : CVE-2024-37891 (`urllib3`) est CRITICAL dans le mock et MEDIUM dans Trivy.
- Trivy brut ne fournit ni contexte de l'actif, ni statut CISA KEV, ni reachability.
- Avec la valeur par défaut `NO_KNOWN_EXPLOIT`, le score réel plafonne à 3 x 3 x 1 = 9, donc P2 au maximum.

---

## Hors section : C5 IaC (B)

Le sujet ne demande pas de section C5 dans `DECISIONS.md`. Noter ici de quoi préparer l'oral.

- [ ] Nombre d'échecs Checkov avant / après :
- [ ] Exceptions `checkov:skip` et justification :

## Journal

| Date | Qui | Décision ou résultat |
|---|---|---|
| 13/12/2026 | A + B | Répartition : A = C1, C2, C6 ; B = C3, C4, C5 |
| 13/12/2026 | B | Export Trivy initial, puis purge de l'historique (à la place de A) ; A doit re-cloner |
