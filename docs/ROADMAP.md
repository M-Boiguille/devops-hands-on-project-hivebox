# HiveBox × Vélo'v — Roadmap mentorée (7 phases)

> Référence : https://devopsroadmap.io/projects/hivebox/
> Une phase = une branche `phase-N-<slug>` = une PR vers `main`. On ne passe à la phase suivante
> qu'après review mentor `APPROVED` + CI verte.

> **Variante open data française** : on garde la démarche HiveBox du roadmap, mais la source de
> données est **Vélo'v** (Métropole de Lyon), en **GBFS v2.3**, temps réel et **sans authentification**.

## Source de données

- **GBFS (temps réel, JSON)** :
  `https://download.data.grandlyon.com/files/rdata/jcd_jcdecaux.jcdvelov/gbfs.json`
  → `station_information.json` (nom, capacité, lat/lon) + `station_status.json` (vélos, bornes, état).
- **Métadonnées (commune, arrondissement)** : WFS `data.grandlyon.com` —
  `.../ows?service=WFS&typename=metropole-de-lyon:jcd_jcdecaux.jcdvelov&outputFormat=application/json`
  (jointure : GBFS `station_id` = WFS `number`).
- **Volume** : ~466 stations, `ttl` 5 s (statut), fraîcheur observée ~30 s.
- **Champs utiles (`station_status`)** : `num_bikes_available`, `num_docks_available`,
  `is_installed`, `is_renting`, `is_returning`, `vehicle_types_available` (mechanical/electrical).
- **3 stations retenues (Lyon / Lyon Sud)** : `7006` (GERLAND), `16005` (VENISSIEUX - GARE),
  `20001` (OULLINS - GARE) — modifiables par variable d'environnement.
- **Périmètre « Lyon Sud »** : filtrable via `commune` / `code_insee` du WFS
  (Lyon 7e/8e, Vénissieux, Saint-Fons, Oullins, Saint-Genis-Laval, Pierre-Bénite, La Mulatière…).
- ⚠️ **Risques** : rate limits, latence, indisponibilité. Dès la Phase 2/3, introduire une
  **abstraction « data source »** (interface + implémentation réelle + implémentation mock/fixtures)
  pour développer et tester sans dépendre du réseau. Ne jamais bloquer sur une API tierce.

## Tableau de bord

| Phase | Module | Thème | Statut | Branche / PR |
|-------|--------|-------|--------|--------------|
| 1 | M1 | Kickoff, Agile, préparation | ✅ merge | #14 |
| 2 | M2 | Code (v0.0.1) + Docker | 🟡 en cours | `phase-2-v0.0.1` |
| 3 | M3 | API testée + CI + qualité | ⬜ | — |
| 4 | M4 | Config env, metrics, Kind, CD | ⬜ | — |
| 5 | M5 | Cache MinIO/Valkey, Helm, IaC, E2E | ⬜ | — |
| 6 | M6 | GitOps Argo CD, sécurité, multi-env | ⬜ | — |
| 7 | M7 | Capstone (projet libre) | ⬜ | — |

Légende : ⬜ à faire · 🟡 en cours · 🟢 PR approuvée · ✅ merge

---

## Phase 1 — Kickoff (module 1)

- Comprendre son rôle, collaboration, SDLC, Agile.
- Choisir la méthode (Kanban recommandé) et le justifier.
- Créer le board Kanban (GitHub Projects), les epics/issues par phase.
- Sélectionner 3 stations Vélo'v (codes `station_id`).
- Rédiger un mini charter : objectifs, non-objectifs, contraintes.

**DoD**
- [ ] Board Kanban opérationnel + issues des 7 phases
- [ ] Méthode Agile choisie + justification (1 paragraphe)
- [ ] 3 codes station Vélo'v notés dans un doc
- [ ] Charter (objectifs / hors-scope / contraintes) commité
- [ ] Pas de code applicatif

## Phase 2 — v0.0.1 + Docker (module 2)

- Fonction qui affiche la version (SemVer `v0.0.1`) puis quitte.
- `Dockerfile` ; build + run local OK.
- Doc de test.

**DoD**
- [ ] Version affichée = `v0.0.1`
- [ ] `docker build` + `docker run` reproductibles
- [ ] README : build, run, test
- [ ] `.dockerignore`, image minimale
- [ ] Conventional Commits à partir d'ici

## Phase 3 — API testée + CI (module 3)

- Endpoints `GET /version` et `GET /availability` (agrégat des 3 stations, données ≤ 1 h).
- Tests unitaires de tous les endpoints.
- Lint code (Pylint) + Dockerfile (Hadolint).
- CI GitHub Actions : lint, build, tests, appel réel de `/version`.
- OpenSSF Scorecard + corrections.

**DoD**
- [ ] Endpoints conformes, JSON, gestion d'erreurs
- [ ] Tests unitaires verts et pertinents
- [ ] Hadolint + Pylint sans erreur bloquante
- [ ] CI verte (lint/build/tests/smoke `/version`)
- [ ] Scorecard configuré, alertes traitées

## Phase 4 — Config, metrics, Kind, CD (module 4)

- Stations Vélo'v configurables par variables d'environnement (codes station).
- `GET /metrics` (métriques Prometheus par défaut).
- `/availability` ajoute `status` : `Closed` (non installée), `Unavailable` (non louable), `Available`.
- Tests d'intégration.
- Kind + Ingress-Nginx + manifestes Kubernetes.
- CI : tests d'intégration, SonarQube/Semgrep, Terrascan.
- CD : image versionnée poussée sur GHCR.

**DoD**
- [ ] Config par env vars (12-factor)
- [ ] `/metrics` + `status` conformes
- [ ] Tests d'intégration en CI
- [ ] Déploiement Kind reproductible (script/Makefile)
- [ ] Scans qualité/sécurité/misconfig en CI
- [ ] Image taguée publiée sur GHCR

## Phase 5 — Cache/store, Helm, IaC, E2E (module 5)

- Cache Valkey, cycle 5 min, refresh ; store MinIO, cycle 5 min.
- Endpoints `/cache`, `/store`, `/readyz` (règles 50 %+1, fraîcheur 2 cycles).
- Métriques custom Prometheus.
- Chart Helm + Kustomize pour l'infra ; readiness probe `/readyz`.
- Grafana Agent → Loki (Grafana Cloud ou local).
- Cluster via Terraform (Azure free tier ou émulateur Floci/Kind).
- Test E2E (Venom) dans Kind en CI.

**DoD**
- [ ] Cache + store fonctionnels et rafraîchis
- [ ] `/readyz` implémente exactement les 3 règles
- [ ] Helm chart paramétrable + Kustomize infra
- [ ] Terraform provisionne le cluster (reproductible)
- [ ] E2E Venom en CI verte
- [ ] Logs visibles dans Loki

## Phase 6 — GitOps, sécurité, multi-env (module 6)

- Améliorations libres, au choix (en justifier au moins 3) :
  Argo CD (GitOps), ExternalDNS, cert-manager, Dependabot, Kyverno,
  multi-env (dev/stage/prod), TestKube, Kubernetes Operator.
- Rétrospective documentée.

**DoD**
- [ ] ≥ 3 améliorations livrées avec justification
- [ ] GitOps déclaratif (si Argo CD choisi)
- [ ] Durcissement sécurité (policy, supply chain)
- [ ] Rétrospective : ce qui a marché / bloqué / prochain

## Phase 7 — Capstone (module 7)

- Projet original (idée + stack libres) suivant la même démarche : requirements → plan → implémentation → review.

**DoD**
- [ ] Requirements + plan
- [ ] Implémentation end-to-end
- [ ] Review finale mentor
