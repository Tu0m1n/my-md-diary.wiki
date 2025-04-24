# 🔁 Synchroniser les notes avec Git (`--sync`)

La commande `--sync` (ou `-y`) permet de sauvegarder vos notes Markdown dans un dépôt Git local, puis de pousser les modifications sur un dépôt distant (GitHub, GitLab, etc.).

Cette fonctionnalité est idéale pour :
- Créer un historique versionné de vos notes
- Sauvegarder vos fichiers `.md` dans un dépôt personnel
- Synchroniser automatiquement après chaque écriture

---

## ✅ Utilisation simple

```bash
./mmdd.sh -y
```

Cela :
1. Se rend dans le dossier de notes défini par `JOURNAL_DIR`
2. Exécute `git add .`
3. Crée un commit avec un message du type :
   ```bash
   Sync 2025-04-24_21h47
   ```
4. Et pousse le commit avec `git push`

---

## ⚠️ Prérequis

Pour que cela fonctionne :
- Le dossier `JOURNAL_DIR` doit être un dépôt Git (`git init` déjà fait)
- Vous devez avoir configuré un `remote` distant (`origin`)
- Vous devez être authentifié (token GitHub ou SSH recommandé)

Si ces conditions ne sont pas remplies, la commande vous affichera un message du type :
```bash
⚠️ Le dossier /chemin/vers/notes n'est pas un dépôt Git. Initialisez-le avec : git init
```

---

## 🔒 Recommandations

Si vous utilisez un dépôt distant (GitHub ou autre) :
- Utilisez un dépôt **privé** si vous stockez des informations sensibles
- Ajoutez un `.gitignore` pour exclure :
  - vos `.gpg`
  - vos `export.*`
  - les notes en `.md` si besoin

---

## 💡 Exemple de configuration avec GitHub

```bash
cd ~/documents/notes
git init
git remote add origin https://github.com/votrecompte/monjournal.git
touch .gitignore
# (ajoutez vos règles d’exclusion)
git add .
git commit -m "🌱 Initialisation de mon journal"
git push -u origin main
```

Ensuite, `./mmdd.sh -y` suffira pour synchroniser à tout moment ✨

---

> 🐇 La synchro Git est une option puissante, mais totalement facultative. mmdd.sh fonctionne aussi sans cloud, sans serveur, sans magie noire.

