# ✍️ Écrire et éditer une note

Dans My MD Diary, tu peux capturer l’instant soit en écrivant directement dans le terminal, soit en ouvrant ton fichier journal dans un éditeur.

---

## ✍️ Mode libre (écriture simple dans le terminal)

```bash
./my-md-diary.sh
```

Cette commande (sans argument) lance le mode **d’écriture libre** :

- Tu écris ta note ligne par ligne
- Tu peux utiliser les retours à la ligne
- Tu termines avec **Ctrl+D**
- La note est ajoutée automatiquement dans le fichier du jour (`YYYY-MM-DD.md`)

> Les apostrophes `'` sont automatiquement converties en `’` pour un rendu typographique propre.

---

## 📝 Éditer manuellement le fichier du jour

```bash
./my-md-diary.sh --edit
```

ou en version courte :

```bash
./my-md-diary.sh -e
```

Cette commande ouvre le fichier du jour dans un éditeur :

- `vim` si tu es en terminal
- `zettlr` si tu es sous WSL avec Windows
- Sinon, l’éditeur par défaut configuré

---

## 🛠️ Détection automatique

Le script détecte automatiquement :

- si tu es sous **Linux**, **WSL** ou **Termux**
- et adapte l’éditeur en conséquence

---

## 📁 Où sont enregistrées les notes ?

Toutes les notes sont ajoutées dans :

```
~/documents/notes/YYYY-MM-DD.md
```

---

**Écrire, éditer… le plus dur, c’est juste d’oser commencer.**

