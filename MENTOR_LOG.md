# Journal de mentorat — HiveBox

Format : une entrée par session. Ne jamais supprimer ; on ajoute en haut.

---

## 2026-12-10 — Mise en place

- Fork `DevOpsHiveHQ/devops-hands-on-project-hivebox` → `M-Boiguille/devops-hands-on-project-hivebox`.
- Clone local + remote `upstream` configuré.
- Profil apprenant : **débutant DevOps (< 6 mois)**, **temps plein 40 h/semaine**.
- Environnement : **KodeKloud Playgrounds** + **émulateur local** (Kind/Floci) + **Azure free tier**.
- Mentorat **avec compte GitHub dédié** (`*-mentor`, identité bot divulguée) : à créer par l'apprenant.
  En attendant : fallback reviews en chat + commentaires `[Mentor-AI]`.
- Création du mentor kit : `AGENTS.md`, `docs/ROADMAP.md`, `docs/COURSES.md`, `docs/SOURCES.md`,
  `docs/MENTORSHIP.md`, template de PR, template d'issue, `scripts/mentor-review.sh`.
- Commit autorisé par l'apprenant. Labels GitHub + board Kanban à créer via `gh`.

**Prochain objectif** : Phase 1 — cadrage (Kanban, méthode Agile, 3 senseBox IDs, charter).

**Décisions ouvertes** :
- Flask ou FastAPI ? (à trancher en début de Phase 2, avec justification)
- Azure free tier : région + budget/garde-fous avant Phase 4.
- Compte mentor : username + PAT à fournir pour activer la review obligatoire.

---

## 2026-12-10 — Suite setup

- Identité mentor : passage à une **GitHub App** (`hivebox-mentor`) plutôt qu'un 2ᵉ compte perso.
  Création UI par l'apprenant ; token d'installation généré par `scripts/github-app-token.sh`.
- Ajout : `docs/GITHUB_APP.md`, `scripts/github-app-token.sh`, `scripts/mentor-gh.sh`,
  `docs/GLOSSARY.md`, `docs/templates/charter.md`.
- Pédagogie : l'apprenant n'a **jamais travaillé dans l'IT** → définir chaque terme non-outil
  (glossaire vivant).
- **openSenseMap** testé : racine `200`, mais `/boxes` → `502 Bad Gateway` (upstream HS, pas local).
  Mitigation décidée : abstraction « data source » + fixtures/mocks dès Phase 2/3.
- Charter : objectif = « passer d'autodidacte à DevOps employable ». Contraintes = 40 h/sem,
  playgrounds + KodeKloud + Hetzner + Azure (~100 $) + serveur local (Ryzen 5 4500, 16 Go, Ubuntu).
- Méthode : **Kanban** recommandé (solo). Pas de 2ᵉ projet d'exercice ; Scrum se simule plus tard.
- Question hors-scope (point 2) non résolue : à clarifier par l'apprenant.

---

## 2026-12-10 — App, sécurité, décisions

- **Incident sécurité** : `~/.config/hivebox/mentor.env` contenait un PAT `ghp_...` en clair
  (exposé). Action : token retiré du fichier, **à révoquer côté GitHub**. Le mentor n'utilise
  que l'App.
- GitHub App `hivebox-mentor` (id 6147622) créée, clé privée OK, **mais pas encore installée**
  sur le repo (`/app/installations` vide). À installer via UI.
- `mentor.env` corrigé (quote non fermée supprimée, ID d'installation au mauvais format retiré).
- Répartition du travail actée : mentor = plomberie faible ROI ; apprenant = cœur DevOps.
  Encodé dans `AGENTS.md`.
- Données : recommandation = openSenseMap pour le roadmap + abstraction `DataSource` +
  variante open data FR en Phase 5/7. À confirmer.
- Azure = cible Terraform (crédits puis free tier/consommation maîtrisée).

### Mise en service de l'App (même jour)

- App **installée** sur le repo : installation id `191196454`, repo `M-Boiguille/devops-hands-on-project-hivebox`.
- Permissions : issues RW, contents RW, metadata R, pull_requests RW, projects RW.
- Token d'installation validé ; commentaire test posté en tant que **`hivebox-mentor[bot]`** (type `Bot`).
- `main` : **1 review obligatoire** activée (gate = approbation de l'App).
- Rappel : PAT `ghp_...` exposé → **à révoquer** par l'apprenant.

---

## 2026-12-10 — Bascule open data française (Vélib')

- Décision apprenant : **B** — source française dès maintenant, contenu adapté (pas d'openSenseMap).
- Source : dataset `velib-disponibilite-en-temps-reel` (opendata.paris.fr), API Opendatasoft v2.1,
  ~1 500 stations, temps réel, **sans auth**. Vérifié en live (HTTP 200).
- 3 stations : `7009` Assemblée Nationale, `15104` HEGP, `12127` Tremblay - Lac des Minimes.
- Domaine adapté : `/availability` remplace `/temperature` ; `status` = `Closed` / `Unavailable` / `Available`.
- Abstraction `DataSource` conservée (mock/fixtures, rate limits). Variante secondaire RTE éCO2mix possible.
- Docs mis à jour : ROADMAP, MENTORSHIP, SOURCES, GLOSSARY, charter.

---

## 2026-12-10 — Bascule finale Vélo'v (Lyon)

- Décision apprenant : **Vélo'v** (Métropole de Lyon), pas Vélib' (Paris).
- GBFS v2.3 officiel : 466 stations, `ttl` 5 s, fraîcheur ~30 s, sans auth.
- Enrichissement WFS `data.grandlyon.com` : `commune`, `nmarrond`, `code_insee` ; jointure
  GBFS `station_id` = WFS `number` (vérifié sur la station 1024 / ROUVILLE).
- 3 stations : `7006` GERLAND, `16005` VENISSIEUX - GARE, `20001` OULLINS - GARE
  (Lyon 7e / Vénissieux / Oullins).
- Vérifié en live : `station_information` + `station_status` HTTP 200, 3 IDs présents.
- Docs : ROADMAP, MENTORSHIP, SOURCES, GLOSSARY, README, template + charter Phase 1.

---

## 2026-12-10 — Phase 1 terminée, Phase 2 démarrée

- Phase 1 mergée (PR #14) : board, Kanban, charter, source Vélo'v, aucun code applicatif.
- Issue #2 fermée ; board → Done. Issue #3 (`phase-2`) → In Progress.
- Phase 2 (`phase-2-v0.0.1`) : app `print("v0.0.1")` + Dockerfile. `docker build`/`run` OK
  (image ~141 MB, sortie `v0.0.1`).
- Revue Phase 2 : manque `.dockerignore`, commande `docker build` du README incorrecte,
  base `python:slim-bookworm` non pinnée, `ADD` → `COPY`.

---

## 2026-12-11 — Phase 2 terminée

- Phase 2 mergée (PR #16) : `app/` version `v0.0.1`, Dockerfile Debian slim,
  utilisateur non-root, `useradd` avant COPY (`api.py` = `app:app`), image 124 MB.
- FastAPI retiré de la Phase 2 (prévu Phase 3). README build/rebuild/run corrigé.
- Issue #3 fermée ; board → Done. Revue mentor : 4 itérations, puis APPROVED.
- Prochaine étape : Phase 3 (API testée + CI + qualité).
