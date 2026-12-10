# Charter — Phase 1

> Cadrage court (1 page max). Remplis les `TODO(apprenant)`, puis commit sur `phase-1-kickoff`.

## 1. Objectif (2 phrases)

<!-- TODO(apprenant) : pourquoi ce projet, et à quoi ressemble le succès ? -->

## 2. Hors-scope (ce qu'on ne fait PAS)

<!-- TODO(apprenant) : ex. pas de compte payant, pas d'app mobile, pas de feature X. -->

## 3. Méthode de travail

- Méthode choisie : **Kanban**
- Pourquoi : Simple et efficace pour du travail autonome. Pratique de SCRUM plus tard dans le parcours.
- Colonnes du board : Todo / In Progress / Done
- Limite WIP : 2

## 4. Contraintes

- Temps : 40 h/semaine
- Environnement : KodeKloud Playgrounds + émulateur local (Kind/Floci) + Hetzner + Azure free tier
- Serveur local : Ryzen 5 4500, 16 Go, Ubuntu
- Budget : 100$/mois
- Langue : FR (docs) / EN (code, noms de fichiers)

## 5. Données & dépendances externes

- Source : **Vélo'v** (Métropole de Lyon) — flux **GBFS v2.3**
  (`https://download.data.grandlyon.com/files/rdata/jcd_jcdecaux.jcdvelov/gbfs.json`), temps réel, sans authentification.
- Enrichissement : WFS `data.grandlyon.com` (`commune`, `code_insee`) pour filtrer **Lyon Sud**.
- 3 codes station retenus : `7006` (GERLAND), `16005` (VENISSIEUX - GARE), `20001` (OULLINS - GARE)
- **Risque** : rate limits / latence / indisponibilité. Mitigation : abstraction « data source » + fixtures/mocks.
- Fréquence de rafraîchissement : 15 mn (à ajuster pendant la progression).

## 6. Critères de succès de la phase 1

- [x] Board Kanban opérationnel (7 phases en issues)
- [x] 3 codes station Vélo'v notés
- [ ] Méthode choisie + justifiée
- [ ] Ce charter complété et commité
- [x] Aucun code applicatif

## 7. Décisions ouvertes

- Flask ou FastAPI ? FastAPI, j'ai déja pratiqué et c'est un standard reconnu.
- Provider cloud principal pour Terraform (Azure vs Hetzner) ? Azure first.
