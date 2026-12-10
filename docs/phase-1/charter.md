# Charter — Phase 1

> Cadrage court (1 page max). Remplis les `TODO(apprenant)`, puis commit sur `phase-1-kickoff`.

## 1. Objectif (2 phrases)

<!-- TODO(apprenant) : pourquoi ce projet, et à quoi ressemble le succès ? -->

## 2. Hors-scope (ce qu'on ne fait PAS)

<!-- TODO(apprenant) : ex. pas de compte payant, pas d'app mobile, pas de feature X. -->

## 3. Méthode de travail

- Méthode choisie : **Kanban**
- Pourquoi : <!-- TODO(apprenant) : 1 phrase -->
- Colonnes du board : Todo / In Progress / Done
- Limite WIP : 2

## 4. Contraintes

- Temps : 40 h/semaine
- Environnement : KodeKloud Playgrounds + émulateur local (Kind/Floci) + Hetzner + Azure free tier
- Serveur local : Ryzen 5 4500, 16 Go, Ubuntu
- Budget : <!-- TODO(apprenant) : ex. Azure 100 $, Hetzner ? -->
- Langue : FR (docs) / EN (code, noms de fichiers)

## 5. Données & dépendances externes

- Source : **Vélib' Métropole** (open data Paris) — dataset `velib-disponibilite-en-temps-reel`
  via l'API Opendatasoft v2.1 (`https://opendata.paris.fr`). Temps réel, sans authentification.
- 3 codes station retenus : `7009` (Assemblée Nationale), `15104` (Hôpital Européen Georges Pompidou), `12127` (Tremblay - Lac des Minimes)
- **Risque** : rate limits / latence / indisponibilité. Mitigation : abstraction « data source » + fixtures/mocks.
- Fréquence de rafraîchissement : <!-- TODO(apprenant) : ex. cache 5 min en phase 5 -->

## 6. Critères de succès de la phase 1

- [x] Board Kanban opérationnel (7 phases en issues)
- [x] 3 codes station Vélib' notés
- [ ] Méthode choisie + justifiée
- [ ] Ce charter complété et commité
- [x] Aucun code applicatif

## 7. Décisions ouvertes

- Flask ou FastAPI ? (à trancher début Phase 2)
- Provider cloud principal pour Terraform (Azure vs Hetzner) ?
