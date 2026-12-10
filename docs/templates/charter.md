# Charter — Phase 1 (à remplir par l'apprenant)

> Un **charter** = document de cadrage court. Il fixe le « pourquoi », le « quoi », le « pas quoi »
> et les contraintes **avant** de coder. 1 page max. À committer dans `docs/phase-1/charter.md`.

## 1. Objectif (2 phrases)

<!-- Pourquoi ce projet, et à quoi ressemble le succès ? -->

## 2. Hors-scope (ce qu'on ne fait PAS)

<!-- Exemples : pas de compte payant, pas d'app mobile, pas de feature X. -->
<!-- C'est ici qu'on bloque le scope creep. -->

## 3. Méthode de travail

- Méthode choisie : **Kanban** (recommandé solo) / Scrum / autre
- Pourquoi :
- Colonnes du board : Todo / In Progress / Done
- Limite WIP : 2

## 4. Contraintes

- Temps : 40 h/semaine
- Environnement : KodeKloud Playgrounds + émulateur local (Kind/Floci) + Hetzner + Azure free tier
- Serveur local : Ryzen 5 4500, 16 Go, Ubuntu
- Budget : à préciser (Azure 100 $, Hetzner ?)
- Langue : FR (docs) / EN (code, noms de fichiers)

## 5. Données & dépendances externes

- Source : **Vélo'v** (Métropole de Lyon) — flux **GBFS v2.3**
  (`https://download.data.grandlyon.com/files/rdata/jcd_jcdecaux.jcdvelov/gbfs.json`), temps réel, sans authentification.
- Enrichissement : WFS `data.grandlyon.com` (`commune`, `code_insee`) pour filtrer **Lyon Sud**.
- 3 codes station retenus : `…`, `…`, `…`
- **Risque** : rate limits / latence / indisponibilité. Mitigation : abstraction « data source » + fixtures/mocks.
- Fréquence de rafraîchissement : à préciser (ex. cache 5 min en phase 5)

## 6. Critères de succès de la phase 1

- [ ] Board Kanban opérationnel (7 phases en issues)
- [ ] Méthode choisie + justifiée
- [ ] 3 codes station Vélo'v notés
- [ ] Ce charter complété et commité
- [ ] Aucun code applicatif

## 7. Décisions ouvertes

- Flask ou FastAPI ? (à trancher début Phase 2)
- Provider cloud principal pour Terraform (Azure vs Hetzner) ?
