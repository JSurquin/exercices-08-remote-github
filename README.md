# TP 2.4 – Remote et GitHub

Ce dépôt est le point de départ pour pratiquer le travail avec un remote.

## Tâches

1. Créer un **dépôt vide** sur GitHub (ou GitLab) — sans README ni .gitignore
2. Ajouter ce dépôt comme remote `origin` : `git remote add origin <url>`
3. Pousser `main` avec tracking : `git push -u origin main`
4. Créer une branche `feature/footer`
5. Ajouter `footer.html`, commiter : `feat: add footer`
6. Pousser la branche : `git push -u origin feature/footer`
7. Sur GitHub : créer une **Pull Request** de `feature/footer` → `main`
8. Merger la PR, puis en local : `git pull` + `git branch -d feature/footer`
