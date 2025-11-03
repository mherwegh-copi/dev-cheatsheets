# GitHub CLI (gh) - Cheatsheet

Guide de référence rapide pour GitHub CLI v2.82.1

## Table des matières

- [Installation et authentification](#installation-et-authentification)
- [Repositories](#repositories)
- [Pull Requests](#pull-requests)
- [Issues](#issues)
- [Releases](#releases)
- [Gists](#gists)
- [Actions (CI/CD)](#actions-cicd)
- [Aliases](#aliases)
- [Configuration](#configuration)

---

## Installation et authentification

### Installation

```bash
# macOS (Homebrew)
brew install gh

# Linux (Debian/Ubuntu)
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh
```

### Authentification

```bash
# Se connecter (ouvre le navigateur)
gh auth login

# Vérifier le statut d'authentification
gh auth status

# Se déconnecter
gh auth logout

# Rafraîchir le token
gh auth refresh
```

---

## Repositories

### Créer et cloner

```bash
# Créer un nouveau repo (public)
gh repo create mon-projet --public

# Créer un nouveau repo (private)
gh repo create mon-projet --private

# Créer un repo avec un template
gh repo create mon-projet --template owner/template-repo

# Créer un repo ET initialiser avec le code local
gh repo create mon-projet --public --source=. --remote=origin --push

# Cloner un repo
gh repo clone owner/repo-name
gh repo clone https://github.com/owner/repo-name

# Cloner votre propre repo
gh repo clone mon-repo
```

### Informations sur le repo

```bash
# Voir les détails du repo actuel
gh repo view

# Voir un repo spécifique
gh repo view owner/repo-name

# Voir dans le navigateur
gh repo view --web

# Lister vos repos
gh repo list

# Lister les repos d'un autre user
gh repo list username

# Limiter les résultats
gh repo list --limit 10

# Filtrer par visibilité
gh repo list --public
gh repo list --private
```

### Forking et syncing

```bash
# Fork un repo
gh repo fork owner/repo-name

# Fork et cloner localement
gh repo fork owner/repo-name --clone

# Sync votre fork avec l'upstream
gh repo sync
```

### Archive et suppression

```bash
# Archiver un repo
gh repo archive owner/repo-name

# Supprimer un repo (confirmation requise)
gh repo delete owner/repo-name

# Supprimer sans confirmation
gh repo delete owner/repo-name --confirm
```

---

## Pull Requests

### Créer une PR

```bash
# Créer une PR (mode interactif)
gh pr create

# Créer une PR avec titre et description
gh pr create --title "Fix bug" --body "Description de la correction"

# Créer une PR en draft
gh pr create --draft

# Créer une PR vers une branche spécifique
gh pr create --base develop

# Créer une PR et ouvrir dans le navigateur
gh pr create --web

# Créer une PR depuis un fichier
gh pr create --title "My PR" --body-file PR_TEMPLATE.md
```

### Lister et voir les PRs

```bash
# Lister les PRs ouvertes
gh pr list

# Lister toutes les PRs (ouvertes, fermées, mergées)
gh pr list --state all

# Lister vos PRs
gh pr list --author @me

# Lister les PRs assignées à vous
gh pr list --assignee @me

# Filtrer par label
gh pr list --label bug
gh pr list --label "help wanted"

# Limiter les résultats
gh pr list --limit 10

# Voir les détails d'une PR
gh pr view 123

# Voir dans le navigateur
gh pr view 123 --web

# Voir le diff
gh pr diff 123

# Voir les checks (CI/CD)
gh pr checks 123
```

### Checkout et review

```bash
# Checkout une PR localement
gh pr checkout 123

# Review une PR
gh pr review 123

# Approuver une PR
gh pr review 123 --approve

# Demander des changements
gh pr review 123 --request-changes --body "Merci de corriger X"

# Commenter une PR
gh pr review 123 --comment --body "LGTM 👍"

# Ajouter un commentaire simple
gh pr comment 123 --body "Super travail !"
```

### Modifier une PR

```bash
# Éditer le titre/description
gh pr edit 123 --title "Nouveau titre" --body "Nouvelle description"

# Changer la base branch
gh pr edit 123 --base develop

# Ajouter des reviewers
gh pr edit 123 --add-reviewer @user1,@user2

# Ajouter des assignees
gh pr edit 123 --add-assignee @user1

# Ajouter des labels
gh pr edit 123 --add-label bug,urgent

# Retirer des labels
gh pr edit 123 --remove-label wip
```

### Merger et fermer

```bash
# Merger une PR (merge commit)
gh pr merge 123

# Squash merge
gh pr merge 123 --squash

# Rebase merge
gh pr merge 123 --rebase

# Merger et supprimer la branche
gh pr merge 123 --delete-branch

# Merger automatiquement quand les checks passent
gh pr merge 123 --auto

# Fermer une PR sans merger
gh pr close 123

# Rouvrir une PR
gh pr reopen 123
```

### Ready for review

```bash
# Marquer une draft PR comme ready
gh pr ready 123

# Convertir en draft
gh pr ready 123 --undo
```

---

## Issues

### Créer une issue

```bash
# Créer une issue (mode interactif)
gh issue create

# Créer avec titre et body
gh issue create --title "Bug: Login ne fonctionne pas" --body "Description..."

# Assigner à quelqu'un
gh issue create --title "Feature" --assignee @user

# Avec labels
gh issue create --title "Bug" --label bug,urgent

# Ouvrir dans le navigateur
gh issue create --web
```

### Lister et voir les issues

```bash
# Lister les issues ouvertes
gh issue list

# Lister toutes les issues
gh issue list --state all

# Filtrer par assignee
gh issue list --assignee @me

# Filtrer par author
gh issue list --author @me

# Filtrer par label
gh issue list --label bug

# Voir les détails d'une issue
gh issue view 42

# Voir dans le navigateur
gh issue view 42 --web

# Voir les commentaires
gh issue view 42 --comments
```

### Modifier et fermer

```bash
# Éditer une issue
gh issue edit 42 --title "Nouveau titre"

# Ajouter des labels
gh issue edit 42 --add-label enhancement

# Fermer une issue
gh issue close 42

# Fermer avec un commentaire
gh issue close 42 --comment "Résolu dans #123"

# Rouvrir une issue
gh issue reopen 42

# Commenter une issue
gh issue comment 42 --body "Merci pour le report !"
```

### Pin, transfer, lock

```bash
# Épingler une issue
gh issue pin 42

# Détacher une issue épinglée
gh issue unpin 42

# Transférer vers un autre repo
gh issue transfer 42 owner/autre-repo

# Verrouiller une issue
gh issue lock 42 --reason "resolved"

# Déverrouiller
gh issue unlock 42
```

---

## Releases

### Créer une release

```bash
# Créer une release
gh release create v1.0.0

# Avec titre et notes
gh release create v1.0.0 --title "Version 1.0.0" --notes "Première version stable"

# Avec des assets (fichiers)
gh release create v1.0.0 app.zip README.pdf

# Release en draft
gh release create v1.0.0 --draft

# Pre-release
gh release create v1.0.0 --prerelease

# Générer automatiquement les notes depuis les commits
gh release create v1.0.0 --generate-notes
```

### Lister et voir

```bash
# Lister les releases
gh release list

# Limiter à 5
gh release list --limit 5

# Voir les détails d'une release
gh release view v1.0.0

# Voir dans le navigateur
gh release view v1.0.0 --web
```

### Télécharger et supprimer

```bash
# Télécharger les assets d'une release
gh release download v1.0.0

# Télécharger un asset spécifique
gh release download v1.0.0 --pattern "*.zip"

# Supprimer une release
gh release delete v1.0.0

# Supprimer sans confirmation
gh release delete v1.0.0 --yes
```

### Éditer une release

```bash
# Éditer une release
gh release edit v1.0.0 --title "Version 1.0.0 - Bugfixes"

# Ajouter des notes
gh release edit v1.0.0 --notes "Corrections de bugs importants"

# Marquer comme latest
gh release edit v1.0.0 --latest

# Retirer le statut draft
gh release edit v1.0.0 --draft=false
```

---

## Gists

### Créer un gist

```bash
# Créer un gist public depuis un fichier
gh gist create script.sh

# Créer un gist privé
gh gist create script.sh --secret

# Avec une description
gh gist create script.sh --desc "Mon script utile"

# Depuis stdin
echo "console.log('Hello')" | gh gist create --filename hello.js

# Plusieurs fichiers
gh gist create file1.txt file2.txt
```

### Lister et voir

```bash
# Lister vos gists
gh gist list

# Limiter à 10
gh gist list --limit 10

# Voir un gist
gh gist view GIST_ID

# Ouvrir dans le navigateur
gh gist view GIST_ID --web
```

### Éditer et supprimer

```bash
# Éditer un gist
gh gist edit GIST_ID

# Ajouter un fichier à un gist
gh gist edit GIST_ID --add newfile.txt

# Supprimer un gist
gh gist delete GIST_ID
```

### Cloner

```bash
# Cloner un gist
gh gist clone GIST_ID
```

---

## Actions (CI/CD)

### Workflows

```bash
# Lister les workflows
gh workflow list

# Voir un workflow
gh workflow view workflow.yml

# Activer/désactiver un workflow
gh workflow enable workflow.yml
gh workflow disable workflow.yml

# Déclencher un workflow manuellement
gh workflow run workflow.yml

# Avec des inputs
gh workflow run workflow.yml --field environment=production
```

### Runs

```bash
# Lister les runs récents
gh run list

# Limiter à 10
gh run list --limit 10

# Filtrer par workflow
gh run list --workflow=ci.yml

# Filtrer par statut
gh run list --status=failure

# Voir les détails d'un run
gh run view 123456

# Voir les logs
gh run view 123456 --log

# Télécharger les logs
gh run download 123456

# Re-run un workflow
gh run rerun 123456

# Re-run seulement les jobs échoués
gh run rerun 123456 --failed

# Annuler un run
gh run cancel 123456

# Supprimer un run
gh run delete 123456
```

### Monitoring en temps réel

```bash
# Regarder un run en temps réel
gh run watch

# Regarder un run spécifique
gh run watch 123456
```

---

## Aliases

### Créer des alias

```bash
# Créer un alias
gh alias set pv 'pr view'

# Maintenant vous pouvez faire :
gh pv 123  # équivalent à gh pr view 123

# Alias avec arguments
gh alias set bugs 'issue list --label=bug'

# Alias avec shell command
gh alias set changelog '!git log --oneline --no-merges'
```

### Gérer les alias

```bash
# Lister les alias
gh alias list

# Supprimer un alias
gh alias delete pv
```

### Exemples d'alias utiles

```bash
# PRs prêtes à review
gh alias set prr 'pr list --state open --label "ready for review"'

# Vos PRs
gh alias set mypr 'pr list --author @me'

# Issues ouvertes
gh alias set bugs 'issue list --label bug --state open'

# Derniers runs CI
gh alias set ci 'run list --limit 5'

# Créer une PR rapidement
gh alias set prc 'pr create --fill'
```

---

## Configuration

### Voir la configuration

```bash
# Voir toute la config
gh config list

# Voir une clé spécifique
gh config get editor

# Définir une valeur
gh config set editor vim

# Réinitialiser une valeur
gh config set editor --reset
```

### Configuration utile

```bash
# Définir l'éditeur
gh config set editor "code --wait"

# Git protocol (https ou ssh)
gh config set git_protocol ssh

# Navigateur
gh config set browser firefox

# Format de sortie
gh config set pager cat  # Désactiver le pager
```

### Extensions

```bash
# Lister les extensions installées
gh extension list

# Installer une extension
gh extension install owner/gh-extension

# Mettre à jour les extensions
gh extension upgrade --all

# Désinstaller une extension
gh extension remove owner/gh-extension
```

---

## Tips & Tricks

### Raccourcis et astuces

```bash
# Utiliser @me pour vous référencer
gh pr list --author @me
gh issue list --assignee @me

# Filtrer par date
gh pr list --search "created:>=2025-01-01"

# JSON output pour scripting
gh pr list --json number,title,state

# Format personnalisé avec jq
gh pr list --json number,title | jq '.[] | "\(.number): \(.title)"'

# Pipeline avec autres commandes
gh pr list --json number -q '.[].number' | xargs -I {} gh pr view {}
```

### Templates

```bash
# Utiliser des templates pour PRs et issues
# Créez .github/PULL_REQUEST_TEMPLATE.md
# ou .github/ISSUE_TEMPLATE/bug_report.md

# Créer une PR avec le template
gh pr create  # Utilisera automatiquement le template
```

### Variables d'environnement

```bash
# Définir un token personnalisé
export GH_TOKEN=ghp_xxxxx

# Changer le repo par défaut
export GH_REPO=owner/repo-name

# Désactiver les couleurs
export NO_COLOR=1

# Format de sortie JSON par défaut
export GH_OUTPUT=json
```

---

## Exemples de workflows

### Créer une PR complète

```bash
# 1. Créer une branche
git checkout -b feature/new-feature

# 2. Faire des commits
git add .
git commit -m "Add new feature"

# 3. Pousser
git push -u origin feature/new-feature

# 4. Créer la PR
gh pr create --title "Add new feature" \
  --body "Description de la feature" \
  --label enhancement \
  --reviewer @teammate
```

### Review workflow

```bash
# 1. Lister les PRs à review
gh pr list --assignee @me

# 2. Checkout la PR
gh pr checkout 123

# 3. Tester localement
npm test

# 4. Review
gh pr review 123 --approve --body "LGTM! ✅"

# 5. Merger
gh pr merge 123 --squash --delete-branch
```

### Release workflow

```bash
# 1. Créer un tag
git tag v1.0.0

# 2. Pousser le tag
git push origin v1.0.0

# 3. Build les assets
npm run build
zip -r dist.zip dist/

# 4. Créer la release
gh release create v1.0.0 dist.zip \
  --title "Version 1.0.0" \
  --generate-notes
```

---

## Aide et documentation

```bash
# Aide générale
gh help

# Aide sur une commande
gh pr --help
gh pr create --help

# Ouvrir la doc dans le navigateur
gh help pr --web

# Version
gh version
```

---

## Ressources

- Documentation officielle : https://cli.github.com/manual/
- Repository : https://github.com/cli/cli
- Extensions : https://github.com/topics/gh-extension

---

**Note** : La plupart des commandes ont des alias courts :
- `gh pr` = `gh pull-request`
- `gh repo` = `gh repository`
- `gh` sans argument = `gh repo view` dans un repo