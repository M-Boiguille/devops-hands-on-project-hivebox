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
