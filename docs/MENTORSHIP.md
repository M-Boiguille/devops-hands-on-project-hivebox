# Fonctionnement du mentorat

## Modèle

Le mentor est **l'agent IA**, opérant un **compte GitHub dédié** (`*-mentor`) ajouté comme
**collaborator (write)** sur ce fork. Ce compte est une identité **bot/IA explicite** — pas un humain.

- Le PAT du compte mentor est stocké **hors repo**, dans `~/.config/hivebox/mentor.env`
  (ou variables d'env), jamais commité.
- L'apprenant travaille sur son compte personnel ; le mentor crée des PR d'exemple, review et approuve.
- Tant que le compte mentor n'existe pas, **fallback** : reviews en chat + commentaires `[Mentor-AI]`
  via le compte apprenant.

## Mise en place du compte mentor (à faire par l'apprenant)

1. Créer un compte GitHub dédié (email dédié / alias), ex. `hivebox-mentor`.
2. Profil : afficher clairement « AI DevOps mentor (bot) ».
3. Générer un **fine-grained PAT** limité au repo `M-Boiguille/devops-hands-on-project-hivebox`,
   permissions : Contents (RW), Pull requests (RW), Issues (RW), Metadata (R). Durée courte, à renouveler.
4. Envoyer le username au mentor, puis l'inviter en collaborator (write) depuis le repo.
5. Fournir le PAT via un fichier local (pas en chat) : `~/.config/hivebox/mentor.env`.
6. Activer la branch protection avec **1 review obligatoire** (voir plus bas).

## Cycle d'une phase

1. **Cadrage** — tu ouvres la phase : objectif, plan en 3-5 étapes, questions.
2. **Implémentation** — tu codes sur `phase-N-<slug>`, commits en Conventional Commits (dès M3).
3. **Auto-vérif** — tu lances les commandes de la DoD et colles les preuves.
4. **PR** — `gh pr create` vers `main` avec le template rempli.
5. **Review** — le mentor lit diff + checks et rend `[BLOCKER]/[IMPORTANT]/[NIT]/[QUESTION]/[PRAISE]`.
6. **Correction** — tu adresses les blockers/importants, tu réponds aux questions.
7. **Clôture** — verdict APPROVED, label, merge, mise à jour de `docs/ROADMAP.md` et `MENTOR_LOG.md`.

## Branches & PR

```
main
 ├── phase-1-kickoff
 ├── phase-2-docker
 ├── phase-3-api-ci
 ...
```

- Jamais de push direct sur `main`.
- 1 PR par phase, titre : `feat(phase-N): <résumé>`.
- PR petite et lisible ; commits propres plutôt que PR multiples.

## Labels

| Label | Sens |
|-------|------|
| `phase:1` … `phase:7` | phase concernée |
| `mentor:blocked` | blockers restants, ne pas merger |
| `mentor:nits` | seulement des nits, merge possible après avis |
| `mentor:approved` | review mentor validée |

## Template de demande d'aide (à copier)

```
Phase : N
Objectif de la session :
Fait :
Preuves (commandes/logs/CI) :
Bloque sur :
Déjà essayé :
Décisions + justification :
```

## Protocole de review (rappel)

- `[BLOCKER]` : bug, sécu, exigence non remplie, CI rouge → merge interdit.
- `[IMPORTANT]` : à corriger avant la phase suivante.
- `[NIT]` : style/forme.
- `[QUESTION]` : vérifier la compréhension.
- `[PRAISE]` : ce qui est bien.

## Protections GitHub (sur `main`)

- Require a pull request before merging.
- Require **1 approving review** (le compte mentor).
- Dismiss stale approvals on new commits.
- Require status checks to pass (compléter quand la CI existe en M3).
- Interdire force-push et bypass.

## Décisions de projet

- **Méthode** : **Kanban** (flux continu, WIP ≤ 2). Pas de Scrum : rôles/cérémonies inadaptés au solo.
- **Données** : **open data française dès la Phase 1** — **Vélo'v** (Métropole de Lyon), flux
  **GBFS v2.3** temps réel sans auth (`download.data.grandlyon.com`), enrichi par le WFS
  `data.grandlyon.com` (`commune`, `code_insee`) pour le périmètre **Lyon Sud**. openSenseMap et
  Vélib' abandonnés. Abstraction `DataSource` conservée (mock/fixtures, rate limits).
- **Cloud** : **Azure** (crédits puis free tier / consommation maîtrisée) comme cible Terraform ;
  Kind local pour dev/CI. Hetzner = option k3s secondaire, hors scope par défaut.

## Rythme (temps plein 40 h/semaine)

- M1 : quelques jours (théorie + cadrage).
- M2–M4 : ~1 phase/semaine.
- M5–M6 : 1–2 semaines/phase (IaC, GitOps, sécurité).
- M7 : projet libre, ~1–2 semaines.
- Chaque session : 1 objectif, 1 preuve, 1 prochain pas. On ne saute pas une phase.
