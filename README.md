# 📝 TP Git – Commandes de base

## 🎯 Objectif
Pratiquer les commandes essentielles de Git sur un dépôt local, sans utiliser les branches ni les merges.

---

## 1. Initialisation
- Crée un dossier de travail et entre dedans.
- Initialise un dépôt Git.
- Vérifie l’état du dépôt.

---

## 2. Premier commit
- Crée un fichier `notes.txt` avec du texte.
- Vérifie l’état du dépôt.
- Ajoute le fichier au suivi.
- Fais un commit avec un message explicite.
- Affiche l’historique des commits.

---

## 3. Modifier et valider
- Ajoute une nouvelle ligne dans `notes.txt`.
- Vérifie l’état.
- Visualise les différences.
- Ajoute le fichier et fais un nouveau commit.
- Affiche l’historique sous forme condensée.

---

## 4. Travailler avec plusieurs fichiers
- Crée deux fichiers : `todo.txt` et `draft.txt`.
- Ajoute uniquement `todo.txt` au suivi et fais un commit.
- Vérifie que `draft.txt` reste non suivi.

---

## 5. Explorer l’historique
- Affiche les détails d’un commit précis.
- Montre les différences introduites par ce commit.
- Affiche l’historique avec graphes.

---

## 6. Annuler un commit avec revert
- Crée une modification dans `todo.txt` et fais un commit.
- Annule ce commit avec `git revert -e` ou `git revert -n`.
- Vérifie l’historique pour constater le commit de revert.

---

## 7. Revenir en arrière dans l’espace de travail
- Modifie `notes.txt` puis annule les changements non ajoutés.
- Modifie encore `notes.txt`, ajoute-le à l’index puis retire-le sans perdre les modifs.
- Vérifie l’état à chaque étape.

---

## 8. Prendre des snapshots intermédiaires
- Crée et commit un fichier `readme.md`.
- Modifie `readme.md`.
- Stocke les changements temporairement.
- Vérifie l’état du dépôt.
- Récupère les changements stockés.

---

## 🚀 Commandes à pratiquer
`git init`, `git status`, `git add`, `git commit`, `git log`, `git log --oneline`,  
`git diff`, `git show`, `git revert -e / -n`,  
`git restore`, `git reset`, `git stash`.