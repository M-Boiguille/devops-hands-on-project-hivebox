# Configurer la GitHub App « mentor »

Une **GitHub App** est une identité bot installée sur ce repo. Elle peut commenter, review et
approuver les PR sous le nom `<app>[bot]` — distincte de ton compte. C'est la voie propre pour un
mentor automatique (vs un 2ᵉ compte perso).

> La **création** d'une App se fait obligatoirement dans l'UI GitHub (pas d'API de création).
> Tout le reste (token, reviews, merge) est automatisé par les scripts du repo.

## 1. Créer l'App (5 min, UI)

1. GitHub → **Settings** → **Developer settings** → **GitHub Apps** → **New GitHub App**.
2. Renseigne :
   - **GitHub App name** : `hivebox-mentor` (unique).
   - **Homepage URL** : `https://github.com/M-Boiguille/devops-hands-on-project-hivebox`
   - **Webhook** : décoche **Active** (aucun webhook nécessaire).
3. **Repository permissions** :
   - **Contents** : Read and write
   - **Pull requests** : Read and write
   - **Issues** : Read and write
   - **Metadata** : Read (automatique)
   - **Projects** : Read and write (optionnel, pour le board)
   - **Checks** : Read (optionnel)
4. **Where can this GitHub App be installed?** → **Only on this account**.
5. **Create GitHub App** → note le **App ID** (visible en haut).
6. Descends → **Private keys** → **Generate a private key** → un `.pem` se télécharge.
7. **Install App** (menu de gauche) → installe-la sur `M-Boiguille` → choisis
   **Only select repositories** → `devops-hands-on-project-hivebox`.
8. Récupère l'**Installation ID** : l'URL de la page d'installation ressemble à
   `https://github.com/settings/installations/12345678` → l'ID est `12345678`.

## 2. Stocker les secrets hors repo

```bash
mkdir -p ~/.config/hivebox
mv ~/Downloads/hivebox-mentor.*.private-key.pem ~/.config/hivebox/mentor-app.pem
chmod 600 ~/.config/hivebox/mentor-app.pem

cat > ~/.config/hivebox/mentor.env <<'EOF'
MENTOR_APP_ID=123456
MENTOR_APP_INSTALLATION_ID=12345678
MENTOR_APP_PRIVATE_KEY=/home/mb/.config/hivebox/mentor-app.pem
EOF
chmod 600 ~/.config/hivebox/mentor.env
```

Ces fichiers sont **hors du repo** et jamais commités (`*.pem` et `.env` sont gitignored).

## 3. Tester le token d'installation

```bash
./scripts/github-app-token.sh            # affiche un token valide ~1h
```

Si ça renvoie un token, l'App est correctement configurée.

## 4. Utiliser l'App comme mentor

```bash
# Exemple : commenter une PR en tant que hivebox-mentor[bot]
GH_TOKEN="$(./scripts/github-app-token.sh)" \
  gh pr comment 1 -R M-Boiguille/devops-hands-on-project-hivebox --body-file review.md

# Ou via le wrapper
./scripts/mentor-gh.sh pr review 12 -R M-Boiguille/devops-hands-on-project-hivebox \
  --approve --body-file review.md
```

Ensuite je passe la protection de `main` à **1 review obligatoire** : l'approbation de l'App
comptera comme la review du mentor.

## Dépannage

- `401` : JWT expiré/clock skew → le script gère `iat`/`exp`.
- `403` : permission manquante → vérifie les **Repository permissions**.
- `404` sur `/app/installations/...` : mauvais **Installation ID**.
- L'App n'apparaît pas comme reviewer : elle doit être **installée** sur le repo (pas seulement créée).
