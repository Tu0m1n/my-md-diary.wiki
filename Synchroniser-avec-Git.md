# 🔄 Synchroniser les notes avec Git

Cette commande permet de synchroniser ton journal local avec un dépôt Git distant (privé ou public).

---

## 🚀 Commande

```bash
./my-md-diary.sh --sync
```

ou

```bash
./my-md-diary.sh -y
```

---

## ⚙️ Ce que fait cette commande

1. Vérifie que le dossier de notes est un dépôt Git (`.git`)
2. Effectue un `git pull --rebase` pour récupérer les dernières modifications distantes
3. Ajoute les nouveaux fichiers avec `git add .`
4. Commit automatiquement avec un message horodaté
5. Envoie tout vers le dépôt avec `git push`

---

## 💡 Astuce

Cette synchronisation est **non destructive** :  
le `pull --rebase` permet d'intégrer les modifications distantes **avant** d'écraser quoi que ce soit.

C’est la méthode la plus douce pour un usage quotidien.

---

## 🛠️ En cas de conflit

Si tu modifies le **même fichier** sur deux machines **sans synchroniser**, un conflit peut apparaître.

Dans ce cas, Git te demandera de résoudre manuellement le conflit via un éditeur de texte ou des outils comme VSCode, Meld, etc.

---

Un journal nomade, c’est bien.  
Un journal nomade **synchronisé**, c’est mieux ✨
