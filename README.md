# 📝 TP Git – Branches, merge et rebase (sans conflits)

## 🎯 Objectif
Pratiquer les commandes Git liées aux **branches**, aux **fusions** et au **rebase**, sans gérer les conflits.

---

## 1. Créer et naviguer entre les branches
- Crée une nouvelle branche `feature` pour développer une nouvelle fonctionnalité.
- Vérifie la branche active.
- Change de branche vers `main`.
- Reviens sur `feature`.
- Liste toutes les branches du dépôt.

---

## 2. Travailler sur plusieurs branches
- Modifie `notes.txt` sur `feature` et fais un commit.
- Change de branche sur `main` et fais un commit sur un fichier différent.

---

## 3. Fast-forward merge
- Reviens sur `main`.
- Fusionne la branche `feature` dans `main` avec un fast-forward merge si possible.
- Vérifie l’historique des commits.

---

## 4. Three-way merge
- Crée deux branches `feature1` et `feature2` à partir de `main`.
- Modifie des fichiers différents sur les deux branches.
- Fais des commits séparés.
- Reviens sur `main` et fais un three-way merge de `feature1` et `feature2`.
- Vérifie l’historique.

---

## 5. Squash and merge (simulé localement)
- Sur une branche `feature_squash`, fais plusieurs petits commits.
- Reviens sur `main` et applique un squash merge pour intégrer tous les commits de `feature_squash` en un seul.
- Vérifie l’historique condensé.

---

## 6. Rebase (sans conflits)
- Crée une branche `feature_rebase` à partir de `main`.
- Fais quelques commits dessus.
- Pendant ce temps, ajoute un commit sur `main` sur un fichier différent.
- Rebase `feature_rebase` sur `main`.
- Vérifie que l’historique de `feature_rebase` est maintenant linéaire.

---

## 7. Pratique générale
- Liste toutes les branches.
- Montre l’historique sous forme graphique.
- Supprime les branches locales qui ne sont plus nécessaires.

---

## 🚀 Commandes à pratiquer
`git branch`, `git checkout`, `git merge`, `git log --oneline --graph --decorate`,  
`git rebase`, `git stash`, `git revert`.
