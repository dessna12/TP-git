# 📝 TP 3 Git – Gestion des conflits (suite TP 2)

## 🎯 Objectif
Apprendre à **détecter et comprendre les conflits Git** lors de merges et rebase, en continuant le travail des TP précédents.

---

## 1. Préparer les branches pour générer un conflit
- À partir du dépôt du TP 2, assure-toi que tu as `main` et des branches comme `feature1` et `feature2`.
- Modifie **le même fichier** (`README.md` ou un autre fichier de test) dans **feature1** et **feature2** sur la **même ligne**.
- Commit les modifications sur chaque branche.

---

## 2. Conflit avec merge
- Reviens sur `main`.
- Fusionne `feature1` dans `main`.
- Fusionne maintenant `feature2` dans `main`.
- Observe le conflit signalé par Git.
- Ouvre le fichier en conflit et note les marqueurs.
- Résous le conflit et commit la résolution.

---

## 3. Conflit avec rebase
- Crée une nouvelle branche `feature_rebase` à partir de `main`.
- Fais des commits sur `feature_rebase` en modifiant le même fichier que sur `main`.
- Sur `main`, fais un commit sur ce même fichier.
- Rebase `feature_rebase` sur `main`.
- Résous le conflit et continue le rebase.

---

## 4. Exercices pratiques
- Générer un conflit volontaire sur un autre fichier (`notes.txt`) et le résoudre.
- Visualiser l’historique après résolution avec `git log --oneline --graph --decorate`.
- Supprimer les branches de test après résolution.

---

## 🚀 Commandes à pratiquer
`git merge`  
`git rebase`  
`git status`  
`git add` / `git commit`  
`git log --oneline --graph --decorate