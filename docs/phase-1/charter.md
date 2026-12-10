# Charter — Phase 1

> Cadrage court (1 page max). Document vivant : à ajuster si le périmètre change.

## 1. Objectif (2 phrases)

Construire une API **FastAPI** qui expose la disponibilité temps réel des stations **Vélo'v** de Lyon / Lyon Sud, en suivant les **7 phases du Dynamic DevOps Roadmap** (code, tests, conteneurs, CI/CD, IaC, observabilité, sécurité). Objectif d'emploi : disposer d'un **projet portfolio de bout en bout**, reproductible et défendable en entretien, qui prouve que je sais **livrer et opérer** un service DevOps — pas seulement écrire du code.

## 2. Hors-scope (ce qu'on ne fait PAS)

- Pas de front-end riche ni d'app mobile : **API + docs OpenAPI** uniquement.
- Pas d'authentification, de comptes utilisateurs ni de paiement.
- Pas d'historique long terme, d'analytics ni de ML : cache/store limités aux besoins de la Phase 5.
- Pas de multi-cloud ni de production 24/7 : Azure free tier + Kind, **pas de SLA contractuel**.
- Pas de microservices : une API monolithique suffit.
- Pas de scraping ni de données personnelles : **open data public uniquement**.

## 3. Méthode de travail

- Méthode choisie : **Kanban**
- Pourquoi : Simple et efficace pour du travail autonome. Pratique de Scrum plus tard dans le parcours.
- Colonnes du board : Todo / In Progress / Done
- Limite WIP : 2

## 4. Contraintes

- Temps : 40 h/semaine
- Environnement : KodeKloud Playgrounds + émulateur local (Kind/Floci) + Hetzner + Azure free tier
- Serveur local : Ryzen 5 4500, 16 Go, Ubuntu
- Budget : 100 $/mois max (Azure free tier + crédits, alerte budget)
- Langue : FR (docs) / EN (code, noms de fichiers)

## 5. Données & dépendances externes

- Source : **Vélo'v** (Métropole de Lyon) — flux **GBFS v2.3**
  (`https://download.data.grandlyon.com/files/rdata/jcd_jcdecaux.jcdvelov/gbfs.json`), temps réel, sans authentification.
- Enrichissement : WFS `data.grandlyon.com` (`commune`, `code_insee`) pour filtrer **Lyon Sud**.
- 3 codes station retenus : `7006` (GERLAND), `16005` (VENISSIEUX - GARE), `20001` (OULLINS - GARE)
- **Risque** : rate limits / latence / indisponibilité. Mitigation : abstraction « data source » + fixtures/mocks.
- Fréquence de rafraîchissement : 15 min (cache ; GBFS `ttl` 5 s, à ajuster en Phase 5).

## 6. Critères de succès de la phase 1

- [x] Board Kanban opérationnel (7 phases en issues)
- [x] 3 codes station Vélo'v notés
- [x] Méthode choisie + justifiée
- [ ] Ce charter complété et commité
- [x] Aucun code applicatif

## 7. Décisions

- **Stack** : **FastAPI** — déjà pratiqué, standard reconnu, documentation OpenAPI automatique.
- **Cloud** : **Azure** en priorité — free tier + crédits, cible Terraform ; **Kind** en local pour dev/CI. Hetzner = option secondaire.
