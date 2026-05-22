# 🌐 Portail Multi-Portfolios — Workflow Git

> Projet de formation | Stack : HTML / CSS / JS | Équipe : 10 personnes | Méthode : Agile / Scrum

---

## 📁 Structure des branches

```
main                        → Version stable (livraison finale de chaque sprint)
└── dev                     → Intégration continue (fusion des features)
    ├── feature/nom-tache   → Travail individuel d'un développeur
    ├── feature/nom-tache
    └── feature/nom-tache
```

### Règle absolue
- ❌ Ne jamais pusher directement sur `main` ou `dev`
- ✅ Tout passe par une branche `feature/` + Pull Request

---



##  Workflow quotidien (chaque développeur)

### Étape 1 — Se mettre à jour

```bash
git checkout dev
git pull origin dev
```

>  Toujours faire cette étape avant de commencer à coder.

---

### Étape 2 — Créer sa branche feature

```bash
git checkout -b feature/nom-de-la-tache
```

**Exemples de noms :**
```
feature/structure-accueil
feature/css-layout
feature/css-responsive
feature/theme-toggle
feature/js-chargement-json
feature/js-filtre
feature/js-routing
```

---

### Étape 3 — Coder et enregistrer

```bash
# Vérifier les fichiers modifiés
git status

# Ajouter les fichiers
git add .

# Créer un commit avec un message clair
git commit -m "feat: ajout HTML sémantique page accueil"

# Répéter autant de fois que nécessaire...
git commit -m "feat: navigation entre les pages"
```

---

### Étape 4 — Envoyer sur GitHub

```bash
git push origin feature/nom-de-la-tache
```

---

### Étape 5 — Ouvrir une Pull Request

1. Aller sur **GitHub → onglet Pull Requests**
2. Cliquer sur **"New Pull Request"**
3. Choisir : `feature/nom-tache` → `dev`
4. Ajouter un titre et une description claire
5. Demander à un coéquipier de **relire le code**
6. Après validation → **Merge** dans `dev`
7. Supprimer la branche feature

---

## Livraison de fin de sprint

À la fin de chaque sprint, le Scrum Master fusionne `dev` dans `main` :

```bash
git checkout main
git pull origin main
git merge dev
git push origin main

# Marquer la version du sprint
git tag sprint-1
git push origin sprint-1
```

---

## Convention des messages de commit

| Préfixe | Usage |
|---|---|
| `init:` | Premier commit, initialisation |
| `feat:` | Nouvelle fonctionnalité |
| `fix:` | Correction d'un bug |
| `style:` | Modification CSS sans impact logique |
| `refactor:` | Restructuration du code |
| `docs:` | Mise à jour de la documentation |

**Exemples :**
```bash
git commit -m "feat: génération dynamique des cartes portfolio"
git commit -m "fix: correction alignement flexbox mobile"
git commit -m "style: ajout animation hover sur les cartes"
git commit -m "docs: mise à jour README workflow Git"
```

---

##  Répartition des branches par équipe

| Équipe | Branches |
|---|---|
| **Team Structure** | `feature/structure-accueil`, `feature/structure-portfolio` |
| **Team Style** | `feature/css-layout`, `feature/css-responsive`, `feature/theme-toggle` |
| **Team Logic** | `feature/js-chargement-json`, `feature/js-filtre`, `feature/js-routing` |

---

## Commandes Git utiles

```bash
# Voir toutes les branches
git branch -a

# Voir l'historique des commits
git log --oneline --graph

# Annuler les modifications non commitées
git checkout -- .

# Voir les différences avant de committer
git diff

# Changer de branche
git checkout nom-branche
```

---

## En cas de conflit

```bash
# 1. Mettre à jour dev
git checkout dev
git pull origin dev

# 2. Revenir sur sa branche et fusionner dev
git checkout feature/ma-tache
git merge dev

# 3. Résoudre les conflits dans VS Code
# Les fichiers en conflit sont marqués avec <<<<<<< HEAD

# 4. Après résolution
git add .
git commit -m "fix: résolution conflit merge dev"
git push origin feature/ma-tache
```

---

##  Planning des sprints

| Sprint | Objectif | Équipes |
|---|---|---|
| Sprint 1 | Setup & HTML de base | Team Structure |
| Sprint 2 | CSS & Design | Team Style + Structure |
| Sprint 3 | JS & Données dynamiques | Team Logic + Style |
| Sprint 4 | Intégration & UX | Toutes les équipes |
| Sprint 5 | Tests & Livraison | Toutes les équipes |

---

*Document maintenu par le Scrum Master — Mettre à jour à chaque début de sprint.*
