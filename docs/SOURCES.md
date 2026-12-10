# Sources & références

## Sources officielles du roadmap (à lire en priorité)

- Getting Started — https://devopsroadmap.io/getting-started/
- FAQ — https://devopsroadmap.io/faq
- Introduction — https://devopsroadmap.io/foundations/introduction/
- Modules 1 à 7 — https://devopsroadmap.io/foundations/module-01/ … `/module-07/`
- Projet HiveBox — https://devopsroadmap.io/projects/hivebox/
- Interview — https://devopsroadmap.io/interview/
- Repo roadmap — https://github.com/DevOpsHiveHQ/dynamic-devops-roadmap

## Documentation technique (référence par domaine)

**App / code**
- Python — https://docs.python.org/3/
- Flask — https://flask.palletsprojects.com/ · FastAPI — https://fastapi.tiangolo.com/
- Vélo'v — GBFS officiel (Métropole de Lyon) — https://download.data.grandlyon.com/files/rdata/jcd_jcdecaux.jcdvelov/gbfs.json
- GBFS — spécification — https://github.com/MobilityData/gbfs
- data.grandlyon.com (WFS/GeoJSON) — https://data.grandlyon.com
- transport.data.gouv.fr (TCL, Dott, Voi) — https://transport.data.gouv.fr
- Semantic Versioning — https://semver.org/
- Twelve-Factor App — https://12factor.net/
- REST API best practices — https://learn.microsoft.com/azure/architecture/best-practices/api-design

**Conteneurs / orchestration**
- Docker docs — https://docs.docker.com/
- Docker best practices — https://docs.docker.com/develop/develop-images/dockerfile_best-practices/
- Hadolint — https://github.com/hadolint/hadolint
- Kubernetes — https://kubernetes.io/docs/
- Kind — https://kind.sigs.k8s.io/
- Ingress-Nginx — https://kubernetes.github.io/ingress-nginx/
- Helm — https://helm.sh/docs/ · Kustomize — https://kustomize.io/
- Kyverno — https://kyverno.io/docs/
- Argo CD — https://argo-cd.readthedocs.io/

**CI/CD / qualité / sécurité**
- GitHub Actions — https://docs.github.com/actions
- GitHub Container Registry — https://docs.github.com/packages/working-with-a-github-packages-registry/working-with-the-container-registry
- OpenSSF Scorecard — https://securityscorecards.dev/
- Pylint — https://pylint.readthedocs.io/
- SonarQube — https://docs.sonarsource.com/
- Semgrep — https://semgrep.dev/docs/
- Terrascan — https://runterrascan.io/
- Venom — https://github.com/ovh/venom
- Dependabot — https://docs.github.com/code-security/dependabot

**Observabilité**
- Prometheus — https://prometheus.io/docs/
- Grafana — https://grafana.com/docs/
- Grafana Loki — https://grafana.com/docs/loki/latest/

**Cloud / IaC**
- Terraform — https://developer.hashicorp.com/terraform/docs
- Azure — https://learn.microsoft.com/azure/
- Azure free account — https://azure.microsoft.com/free/
- Floci (émulateur local) — https://github.com/floci-io/floci

**Outils**
- Git — https://git-scm.com/doc
- Conventional Commits — https://www.conventionalcommits.org/
- Trunk-based development — https://trunkbaseddevelopment.com/

## Livres (lecture de fond, non bloquante)

- *The Phoenix Project* — Kim, Behr, Spafford
- *The DevOps Handbook* — Kim, Debois, Willis, Humble
- *Accelerate* — Forsgren, Humble, Kim
- *Site Reliability Engineering* (Google) — https://sre.google/books/

## Ce qu'il faut me fournir au fil de l'eau (mentor)

À chaque session, donne-moi :
1. La **phase** en cours et l'objectif de la session.
2. Ce que tu as fait (commandes, fichiers, lien de PR).
3. Les **preuves** : sortie de tests, logs, capture CI, `docker build`, etc.
4. Où tu bloques + ce que tu as déjà essayé.
5. Tes **décisions** importantes avec une phrase de justification.

À fournir une fois :
- Ton niveau, objectif (date), heures/semaine.
- Accès/env : Kind local, KodeKloud, compte Azure free tier.
- Choix de stack (Flask/FastAPI) + OS de dev.
- Toute doc/PDF/cours payant à utiliser comme référence.

## Règles de sourçage

- Je ne cite que des URLs que j'ai vérifiées ou que tu m'as données.
- Si une URL est incertaine je le dis (« à vérifier »).
- Tu peux me coller des extraits de docs ; je m'appuierai dessus plutôt que d'inventer.
