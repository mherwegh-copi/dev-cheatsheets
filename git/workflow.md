# Git Workflow - Guide complet du développement

Guide pratique du workflow Git moderne avec branches, pull requests, review et merge.

## Table des matières

- [Vue d'ensemble](#vue-densemble)
- [Le cycle complet](#le-cycle-complet)
- [Étape par étape détaillée](#étape-par-étape-détaillée)
- [Best practices](#best-practices)
- [Conventions de nommage](#conventions-de-nommage)
- [Résolution de conflits](#résolution-de-conflits)
- [Scénarios courants](#scénarios-courants)

---

## Vue d'ensemble

### Les acteurs du workflow

```
Specs → Branche → Commits → Push → Pull Request → Review → Merge → Deploy
  ↓        ↓         ↓        ↓         ↓            ↓        ↓       ↓
Product  Dev     Code     GitHub    GitHub      Team     main    Production
```

### Branches principales

| Branche | Rôle | Protection |
|---------|------|------------|
| `main` | Code en production | ✅ Protégée, nécessite PR + review |
| `develop` | Code en développement (optionnel) | ⚠️ Semi-protégée |
| `feature/*` | Nouvelles fonctionnalités | 🔓 Libre |
| `fix/*` | Corrections de bugs | 🔓 Libre |
| `hotfix/*` | Corrections urgentes en prod | ⚠️ Accès limité |

---

## Le cycle complet

### 📋 Phase 1 : Préparation (Product/PM)

```
1. Specs écrites
   - User stories
   - Critères d'acceptation
   - Maquettes/designs (si UI)
   - API specs (si backend)

2. Issue créée sur GitHub
   - Titre clair
   - Description détaillée
   - Labels (feature, bug, etc.)
   - Assignée à un développeur
```

### 💻 Phase 2 : Développement (Dev)

```
1. Créer une branche depuis main
2. Développer la fonctionnalité
3. Commits réguliers
4. Tests locaux
5. Push de la branche
```

### 🔀 Phase 3 : Pull Request (Dev)

```
1. Créer la PR sur GitHub
2. Remplir la description
3. Demander des reviewers
4. Attendre les reviews
```

### 👀 Phase 4 : Code Review (Team)

```
1. Review du code
2. Commentaires et suggestions
3. Demandes de changements (si nécessaire)
4. Approbation
```

### ✅ Phase 5 : Merge (Dev/Lead)

```
1. Merger la PR dans main
2. Supprimer la branche feature
3. Vérifier le deploy automatique
```

### 🚀 Phase 6 : Deploy (Automatique ou Manuel)

```
1. CI/CD déclenché
2. Tests automatisés
3. Deploy en staging
4. Tests manuels (QA)
5. Deploy en production
```

---

## Étape par étape détaillée

### 📝 Étape 0 : Vous recevez les specs

**Exemple de specs pour une feature :**

```markdown
# Feature : Endpoint pour créer une course

## Description
Permettre aux utilisateurs de créer une nouvelle course via l'API.

## User Story
En tant qu'utilisateur authentifié, je veux créer une course
pour réserver un trajet.

## Critères d'acceptation
- [ ] POST /api/rides endpoint créé
- [ ] Validation des données (pickup, dropoff, datetime)
- [ ] Authentification requise
- [ ] Enregistrement dans Supabase
- [ ] Retourne l'ID de la course créée
- [ ] Tests unitaires écrits

## API Spec
POST /api/rides
Body: {
  pickup_location: "Paris",
  dropoff_location: "Lyon",
  scheduled_at: "2025-11-05T10:00:00Z"
}

Response: {
  success: true,
  ride: { id, user_id, ... }
}
```

---

### 🌿 Étape 1 : Créer une branche

**Toujours partir de `main` à jour :**

```bash
# 1. Se placer sur main
git checkout main

# 2. Récupérer les dernières modifications
git pull origin main

# 3. Créer une nouvelle branche
git checkout -b feature/create-ride-endpoint

# Vérifier que vous êtes sur la bonne branche
git branch
# * feature/create-ride-endpoint
#   main
```

**Conventions de nommage :**
```
feature/nom-de-la-feature    → Nouvelle fonctionnalité
fix/nom-du-bug               → Correction de bug
hotfix/nom-critique          → Correction urgente
refactor/nom-du-refacto      → Refactoring
docs/nom-de-la-doc           → Documentation
test/nom-du-test             → Ajout de tests
```

---

### 💻 Étape 2 : Développer

**Cycle de développement :**

```bash
# 1. Créer/modifier les fichiers
code src/routes/rides.ts

# 2. Vérifier ce qui a changé
git status

# 3. Voir les modifications ligne par ligne
git diff

# 4. Tester localement
npm run dev
npm test

# 5. Vérifier que tout compile
npm run type-check
npm run lint
```

**Exemple de développement pour notre feature :**

```typescript
// src/routes/rides.ts
import { FastifyInstance } from 'fastify';
import { supabase } from '../config/supabase';

export default async function ridesRoutes(fastify: FastifyInstance) {
  // POST /api/rides - Créer une course
  fastify.post('/rides', {
    onRequest: [fastify.authenticate],  // Auth requise
  }, async (request, reply) => {
    const { pickup_location, dropoff_location, scheduled_at } = request.body;

    // Validation
    if (!pickup_location || !dropoff_location) {
      return reply.code(400).send({
        success: false,
        error: 'VALIDATION_ERROR',
        message: 'pickup_location and dropoff_location are required'
      });
    }

    // Créer la course
    const { data, error } = await supabase
      .from('rides')
      .insert({
        user_id: request.user!.id,
        pickup_location,
        dropoff_location,
        scheduled_at,
        status: 'pending'
      })
      .select()
      .single();

    if (error) {
      return reply.code(500).send({
        success: false,
        error: 'DATABASE_ERROR',
        message: error.message
      });
    }

    return { success: true, ride: data };
  });
}
```

---

### 📦 Étape 3 : Commits

**Faire des commits atomiques et réguliers :**

```bash
# 1. Ajouter les fichiers modifiés
git add src/routes/rides.ts

# 2. Commiter avec un message clair
git commit -m "feat: add POST /api/rides endpoint for creating rides"

# 3. Continuer le développement...
# Ajouter les tests
git add src/routes/__tests__/rides.test.ts
git commit -m "test: add unit tests for rides endpoint"

# Ajouter la validation
git add src/schemas/ride.ts
git commit -m "feat: add ride validation schema"

# 4. Voir l'historique
git log --oneline
```

**Convention de messages de commit (Conventional Commits) :**

```
feat: nouvelle fonctionnalité
fix: correction de bug
docs: modification de documentation
style: formatage, point-virgule manquant, etc.
refactor: refactoring du code
test: ajout ou modification de tests
chore: mise à jour des dépendances, config, etc.
```

**Exemples :**
```bash
git commit -m "feat: add user authentication endpoint"
git commit -m "fix: resolve null pointer in ride creation"
git commit -m "docs: update API documentation for rides"
git commit -m "test: add integration tests for auth flow"
git commit -m "refactor: extract validation logic to utils"
```

---

### ⬆️ Étape 4 : Push vers GitHub

**Pousser votre branche :**

```bash
# Premier push (créer la branche sur GitHub)
git push -u origin feature/create-ride-endpoint

# Pushs suivants (la branche existe déjà)
git push
```

**Si vous avez oublié de pull avant de commencer :**

```bash
# 1. Fetch les changements
git fetch origin

# 2. Rebase votre branche sur main à jour
git rebase origin/main

# 3. Résoudre les conflits si nécessaire
# 4. Push (force push si rebase)
git push --force-with-lease
```

---

### 🔀 Étape 5 : Créer une Pull Request

**Via GitHub CLI :**

```bash
gh pr create \
  --title "feat: Add endpoint to create rides" \
  --body "## Description
Implémente l'endpoint POST /api/rides pour créer des courses.

## Changements
- ✅ Endpoint POST /api/rides
- ✅ Validation des données
- ✅ Authentification requise
- ✅ Tests unitaires
- ✅ Documentation API

## Tests
- [x] Tests unitaires passent
- [x] Tests d'intégration passent
- [x] Testé manuellement avec Postman

## Checklist
- [x] Code suit les conventions du projet
- [x] Tests ajoutés
- [x] Documentation mise à jour
- [x] Pas de breaking changes

Closes #42" \
  --label "feature" \
  --reviewer @teammate
```

**Via l'interface GitHub :**

1. Aller sur GitHub.com
2. Vous verrez un bouton "Compare & pull request"
3. Remplir le formulaire :
   - **Titre** : Court et descriptif
   - **Description** : Détaillée avec contexte
   - **Reviewers** : Sélectionner les personnes
   - **Labels** : feature, bug, etc.
   - **Linked issues** : Lier l'issue (#42)

**Template de description de PR :**

```markdown
## Description
Brève description de ce que fait cette PR.

## Type de changement
- [ ] Bug fix (non-breaking change qui corrige un problème)
- [x] New feature (non-breaking change qui ajoute une fonctionnalité)
- [ ] Breaking change (correction ou fonctionnalité qui casserait l'existant)
- [ ] Documentation

## Changements effectués
- Ajout de l'endpoint POST /api/rides
- Validation des inputs avec Zod
- Tests unitaires pour tous les cas
- Documentation de l'API

## Comment tester
1. Démarrer le serveur : `npm run dev`
2. Faire une requête POST vers /api/rides avec :
```json
{
  "pickup_location": "Paris",
  "dropoff_location": "Lyon",
  "scheduled_at": "2025-11-05T10:00:00Z"
}
```
3. Vérifier que la course est créée

## Checklist
- [x] Mon code suit le style guide du projet
- [x] J'ai fait une auto-review de mon code
- [x] J'ai commenté mon code, surtout les parties complexes
- [x] J'ai mis à jour la documentation
- [x] Mes changements ne génèrent pas de nouveaux warnings
- [x] J'ai ajouté des tests qui prouvent que mon fix/feature fonctionne
- [x] Les tests unitaires passent localement
- [x] Toutes les dépendances sont à jour

## Screenshots (si applicable)
N/A (backend)

## Liens
- Issue: #42
- Documentation: [API_DOCS.md](docs/API_DOCS.md)
```

---

### 👀 Étape 6 : Code Review

**Le reviewer va :**

1. **Lire la description de la PR**
2. **Regarder les fichiers modifiés**
3. **Vérifier :**
   - ✅ Le code fonctionne
   - ✅ Pas de bugs évidents
   - ✅ Respect des conventions
   - ✅ Tests présents
   - ✅ Pas de problèmes de sécurité
   - ✅ Performance acceptable
   - ✅ Documentation à jour

4. **Faire des commentaires :**

```
Commentaires possibles :
✅ LGTM (Looks Good To Me) → Approuvé
💬 Nitpick : Suggestion mineure (optionnelle)
🔴 Request changes : Doit être corrigé
💡 Suggestion : Amélioration possible
❓ Question : Besoin de clarification
```

**Exemple de review sur GitHub :**

```markdown
## Review générale
Beau travail ! L'implémentation est propre et bien testée.

## Commentaires spécifiques

**src/routes/rides.ts:45**
💬 Nitpick : On pourrait extraire la validation dans un middleware réutilisable.
```typescript
// Suggestion
const validateRideInput = async (request, reply) => {
  // validation logic
}
```

**src/routes/rides.ts:67**
🔴 Request change : Il manque la gestion du cas où l'utilisateur essaie de créer une course dans le passé.
```typescript
if (new Date(scheduled_at) < new Date()) {
  return reply.code(400).send({ error: 'scheduled_at must be in the future' })
}
```

**src/routes/__tests__/rides.test.ts:12**
✅ Super ! Les tests couvrent bien les cas d'erreur.

## Verdict
🔴 Changes requested : Merci de corriger le point sur scheduled_at puis je re-review.
```

---

### 🔧 Étape 7 : Corriger selon les reviews

**Si des changements sont demandés :**

```bash
# 1. Faire les corrections
code src/routes/rides.ts

# 2. Commiter
git add src/routes/rides.ts
git commit -m "fix: add validation for scheduled_at in the past"

# 3. Push (la PR se met à jour automatiquement)
git push

# 4. Répondre aux commentaires sur GitHub
# "Fixed! Merci pour la suggestion 👍"
```

**Répondre aux reviews :**

```markdown
> Il manque la gestion du cas où l'utilisateur essaie de créer une course dans le passé.

✅ Corrigé dans le commit abc123. J'ai ajouté :
- Validation de scheduled_at
- Test unitaire pour ce cas
- Message d'erreur clair
```

---

### ✅ Étape 8 : Approbation

**Une fois approuvé :**

```
✅ 2 approvals required
✅ @teammate approved
✅ @tech-lead approved
✅ All checks passed (CI/CD)
```

Le reviewer peut laisser un message :

```markdown
## ✅ LGTM!

Toutes mes suggestions ont été prises en compte.
Le code est propre, bien testé et prêt à merger.

Beau travail ! 🎉
```

---

### 🔀 Étape 9 : Merge

**Trois stratégies de merge :**

#### 1. Merge Commit (par défaut)
```bash
gh pr merge 123 --merge

# Crée un commit de merge
main: A---B---C-------M
              \     /
feature:       D---E
```

**Avantages** :
- ✅ Historique complet préservé
- ✅ On voit clairement les features

**Inconvénients** :
- ❌ Historique peut être chargé
- ❌ Commits de merge multiples

#### 2. Squash and Merge (recommandé)
```bash
gh pr merge 123 --squash

# Combine tous les commits en un seul
main: A---B---C---D'
feature: D---E---F (disparaît)
```

**Avantages** :
- ✅ Historique propre et linéaire
- ✅ Un commit = une feature
- ✅ Facilite le revert

**Inconvénients** :
- ❌ Perd les commits intermédiaires
- ❌ Plus difficile de voir l'évolution

#### 3. Rebase and Merge
```bash
gh pr merge 123 --rebase

# Rejoue les commits sur main
main: A---B---C---D---E---F
feature: (disparaît)
```

**Avantages** :
- ✅ Historique linéaire
- ✅ Garde tous les commits

**Inconvénients** :
- ❌ Change les SHA des commits
- ❌ Plus complexe

**Recommandation pour votre projet :**
```bash
# Utiliser squash pour les features
gh pr merge 123 --squash --delete-branch

# Message de commit suggéré :
feat: add endpoint to create rides (#123)

Implements POST /api/rides with validation,
authentication and tests.

Co-authored-by: @teammate
```

---

### 🗑️ Étape 10 : Nettoyage

**Après le merge :**

```bash
# 1. Retourner sur main
git checkout main

# 2. Pull les changements (avec votre PR mergée)
git pull origin main

# 3. Supprimer la branche locale
git branch -d feature/create-ride-endpoint

# 4. Vérifier que tout est propre
git branch
# * main

# 5. Vérifier l'historique
git log --oneline -5
```

**La branche remote est déjà supprimée si vous avez utilisé :**
```bash
gh pr merge --delete-branch
```

---

## Best Practices

### ✅ À FAIRE

#### Commits
```bash
# ✅ Commits atomiques et fréquents
git commit -m "feat: add user validation"
git commit -m "test: add user validation tests"
git commit -m "docs: update user API documentation"

# ✅ Messages clairs et en anglais
git commit -m "fix: resolve race condition in payment processing"

# ✅ Pousser régulièrement
git push  # Au moins une fois par jour
```

#### Pull Requests
```bash
# ✅ PRs petites et focalisées
- 1 feature = 1 PR
- Maximum 300-500 lignes changées
- Facile à review (< 30 minutes)

# ✅ Description complète
- Contexte
- Changements
- Tests
- Screenshots si UI
- Comment tester

# ✅ Tests avant la PR
npm run test
npm run lint
npm run type-check
npm run build
```

#### Reviews
```bash
# ✅ Review rapide (< 24h)
# ✅ Commentaires constructifs
# ✅ Suggérer des solutions
# ✅ Approuver si OK
```

### ❌ À ÉVITER

```bash
# ❌ Commits énormes
git add .
git commit -m "stuff"  # 50 fichiers changés

# ❌ Messages vagues
git commit -m "fix"
git commit -m "wip"
git commit -m "ça marche"

# ❌ Commiter directement sur main
git checkout main
git commit -m "quick fix"  # ❌ Non !

# ❌ PRs gigantesques
- 2000 lignes changées
- 20 fichiers modifiés
- Plusieurs features en une fois

# ❌ Oublier les tests
# ❌ Merger sans review
# ❌ Forcer le push sans raison
git push --force  # ❌ Dangereux !
```

---

## Conventions de nommage

### Branches

```
feature/nom-descriptif       → Nouvelle feature
fix/description-du-bug       → Bug fix
hotfix/critical-security     → Correction urgente
refactor/nom-du-module       → Refactoring
docs/what-changed            → Documentation
test/what-is-tested          → Tests
chore/what-is-updated        → Maintenance

Exemples :
feature/user-authentication
feature/ride-cancellation
fix/payment-timeout
fix/invalid-email-validation
hotfix/security-token-leak
refactor/database-queries
docs/api-endpoints
test/integration-supabase
chore/update-dependencies
```

### Commits

```
feat: ajout d'une fonctionnalité
fix: correction d'un bug
docs: documentation
style: formatage, pas de changement de code
refactor: refactoring sans changement de comportement
test: ajout/modification de tests
chore: tâches de maintenance
perf: amélioration de performance
ci: changements CI/CD

Exemples :
feat: add user profile page
feat(api): add endpoint to delete rides
fix: resolve memory leak in websocket
fix(auth): correct token expiration time
docs: update README with deployment steps
docs(api): document rides endpoints
test: add unit tests for payment service
refactor: extract validation logic to utils
chore: update dependencies to latest versions
perf: optimize database queries with indexing
```

### Pull Requests

```
Titre : [type] Description courte

feat: Add ride creation endpoint
fix: Resolve payment processing timeout
docs: Update API documentation
refactor: Improve error handling
test: Add integration tests for auth

Description :
- Contexte clair
- Liste des changements
- Comment tester
- Liens vers issues
```

---

## Résolution de conflits

### Quand des conflits apparaissent

```bash
# Scénario : Votre branche est en conflit avec main

# 1. Récupérer les derniers changements
git fetch origin

# 2. Rebase sur main
git rebase origin/main

# 3. Git s'arrête sur le conflit
Auto-merging src/routes/rides.ts
CONFLICT (content): Merge conflict in src/routes/rides.ts
```

### Résoudre le conflit

```typescript
// src/routes/rides.ts

<<<<<<< HEAD (votre code)
const result = await supabase.from('rides').insert(data);
=======
const { data, error } = await supabase.from('rides').insert(rideData);
>>>>>>> origin/main (code de main)
```

**Choisir la bonne version :**

```typescript
// Après résolution manuelle
const { data, error } = await supabase.from('rides').insert(data);
```

**Continuer le rebase :**

```bash
# 1. Marquer comme résolu
git add src/routes/rides.ts

# 2. Continuer le rebase
git rebase --continue

# 3. Si d'autres conflits, répéter
# Sinon, terminer avec :
git push --force-with-lease
```

### Annuler un rebase

```bash
# Si ça tourne mal
git rebase --abort

# Retour à l'état avant rebase
```

---

## Scénarios courants

### Scénario 1 : Oubli de pull avant de commencer

```bash
# Vous avez commencé à coder sans pull

# 1. Sauvegarder votre travail
git stash

# 2. Pull les changements
git pull origin main

# 3. Récupérer votre travail
git stash pop

# 4. Résoudre les conflits si nécessaire
```

### Scénario 2 : Commit sur la mauvaise branche

```bash
# Vous avez commité sur main au lieu de feature

# 1. Créer la bonne branche SANS changer de branche
git branch feature/my-feature

# 2. Reset main (annuler le commit)
git reset --hard origin/main

# 3. Aller sur la nouvelle branche
git checkout feature/my-feature

# Votre commit est maintenant sur feature !
```

### Scénario 3 : Modifier le dernier commit

```bash
# Vous venez de commit mais il manque un fichier

# 1. Ajouter le fichier oublié
git add forgotten-file.ts

# 2. Amender le dernier commit
git commit --amend --no-edit

# 3. Force push si déjà poussé
git push --force-with-lease
```

### Scénario 4 : Annuler le dernier commit

```bash
# Vous voulez annuler le dernier commit

# Option 1 : Garder les modifications
git reset --soft HEAD~1

# Option 2 : Supprimer les modifications
git reset --hard HEAD~1

# ⚠️ Si déjà poussé, éviter ! Ou :
git push --force-with-lease
```

### Scénario 5 : Hotfix en urgence

```bash
# Bug critique en production !

# 1. Partir de main
git checkout main
git pull origin main

# 2. Créer branche hotfix
git checkout -b hotfix/critical-security-fix

# 3. Fix rapide
git add .
git commit -m "hotfix: patch security vulnerability"

# 4. Push et PR immédiate
git push -u origin hotfix/critical-security-fix
gh pr create --title "HOTFIX: Security vulnerability" --label "urgent"

# 5. Merger sans attendre review (si vraiment urgent)
gh pr merge --squash --delete-branch

# 6. Deploy immédiat
```

---

## Récapitulatif visuel

```
┌─────────────────────────────────────────────────────────────┐
│                    WORKFLOW COMPLET                         │
└─────────────────────────────────────────────────────────────┘

📋 SPECS REÇUES
   │
   ├─ Lire et comprendre
   ├─ Poser des questions si flou
   └─ Estimer le temps nécessaire
   │
   ↓
🌿 CRÉER BRANCHE
   │
   ├─ git checkout main
   ├─ git pull origin main
   └─ git checkout -b feature/nom
   │
   ↓
💻 DÉVELOPPER
   │
   ├─ Coder la feature
   ├─ Tester localement (npm run dev)
   ├─ Écrire les tests (npm test)
   └─ Vérifier le build (npm run build)
   │
   ↓
📦 COMMITS
   │
   ├─ git add .
   ├─ git commit -m "feat: description"
   └─ Répéter (commits atomiques)
   │
   ↓
⬆️  PUSH
   │
   └─ git push -u origin feature/nom
   │
   ↓
🔀 PULL REQUEST
   │
   ├─ gh pr create (ou UI GitHub)
   ├─ Remplir description complète
   ├─ Ajouter reviewers
   └─ Lier l'issue (#42)
   │
   ↓
👀 CODE REVIEW
   │
   ├─ Reviewer lit le code
   ├─ Commentaires et suggestions
   └─ Approbation ou demandes de changements
   │
   ├─ SI CHANGEMENTS DEMANDÉS
   │   │
   │   ├─ Faire les corrections
   │   ├─ git commit + git push
   │   └─ Retour à CODE REVIEW
   │
   ↓
✅ APPROUVÉ
   │
   ├─ ✓ 2 reviewers approved
   ├─ ✓ CI/CD passed
   └─ ✓ No conflicts
   │
   ↓
🔀 MERGE
   │
   ├─ gh pr merge --squash
   └─ gh pr merge --delete-branch
   │
   ↓
🚀 DEPLOY AUTOMATIQUE
   │
   ├─ CI/CD démarre
   ├─ Tests en staging
   └─ Deploy en production
   │
   ↓
🗑️  NETTOYAGE
   │
   ├─ git checkout main
   ├─ git pull
   └─ git branch -d feature/nom
   │
   ↓
🎉 FEATURE EN PRODUCTION !
```

---

## Commandes Git essentielles

### Statut et informations

```bash
git status                    # Voir l'état actuel
git log --oneline -10         # Voir les 10 derniers commits
git log --graph --oneline     # Voir l'historique graphique
git diff                      # Voir les modifications non staged
git diff --staged             # Voir les modifications staged
git branch                    # Lister les branches locales
git branch -r                 # Lister les branches remote
```

### Branches

```bash
git branch nom                # Créer une branche
git checkout nom              # Changer de branche
git checkout -b nom           # Créer et changer
git branch -d nom             # Supprimer branche (safe)
git branch -D nom             # Supprimer branche (force)
git push origin --delete nom  # Supprimer branche remote
```

### Commits

```bash
git add .                     # Stager tous les fichiers
git add fichier.ts            # Stager un fichier spécifique
git commit -m "message"       # Commit avec message
git commit --amend            # Modifier le dernier commit
git reset --soft HEAD~1       # Annuler dernier commit (garder modifs)
git reset --hard HEAD~1       # Annuler dernier commit (supprimer modifs)
```

### Synchronisation

```bash
git fetch origin              # Récupérer les changements (sans merge)
git pull origin main          # Récupérer et merger
git push origin nom           # Pousser une branche
git push -u origin nom        # Pousser et tracker
git push --force-with-lease   # Force push safe
```

### Stash

```bash
git stash                     # Sauvegarder les modifs non commitées
git stash pop                 # Récupérer et supprimer du stash
git stash list                # Voir tous les stashs
git stash apply               # Récupérer sans supprimer
git stash drop                # Supprimer un stash
```

---

## Ressources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Git Cheatsheet](https://education.github.com/git-cheat-sheet-education.pdf)

---

**Pro tip** : Utilisez `git log --graph --oneline --all` pour visualiser votre historique !