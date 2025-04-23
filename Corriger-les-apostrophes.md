# 🧼 Corriger les apostrophes

Certaines apostrophes `'` ne sont pas typographiques, surtout en terminal.  
Cette commande permet de les remplacer automatiquement par des **apostrophes typographiques intelligentes `’`**.

---

## 🚀 Commande

```bash
./my-md-diary.sh --lint
```

ou plus court :

```bash
./my-md-diary.sh -l
```

---

## 🧠 Ce que fait cette commande

- Parcourt toutes les notes `.md`
- Repère les `'` simples
- Les remplace par `’` (apostrophe courbe typographique)
- Affiche un rapport de corrections effectuées

---

## 📦 Exemple de transformation

Avant :

```
Aujourd'hui, c'est l'printemps.
```

Après :

```
Aujourd’hui, c’est l’printemps.
→ 3 correction(s) automatique(s) appliquée(s).
```

---

## 📁 Où agit-elle ?

Dans le dossier principal de notes :

```
~/documents/notes/
```

Tous les fichiers `.md` sont modifiés **en place**.

---

## ❓ Pourquoi faire ça ?

- Pour un rendu plus propre si tu exportes en `.html` ou `.pdf`
- Pour avoir un style cohérent et plus agréable à lire

---

Corriger, ce n’est pas trahir.  
C’est redonner forme à l’intention.

