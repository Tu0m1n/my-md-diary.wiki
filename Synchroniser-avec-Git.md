# 🔄 Synchroniser avec Git

Tu veux que ton journal soit versionné ? Sauvegardé automatiquement ?  
**My MD Diary** propose une commande pour synchroniser tes notes avec Git, si le dossier est bien initialisé.

---

## 🚀 Commande

```bash
./my-md-diary.sh --sync
```

ou plus court :

```bash
./my-md-diary.sh -y
```

---

## 📁 Comment ça marche ?

Cette commande :

1. Vérifie que tu es dans un dépôt Git
2. Ajoute tous les fichiers modifiés
3. Fait un commit automatique avec un message horodaté
4. Pousse les changements vers l’origine (`origin main`)

---

## 🛠️ Préparation (une seule fois)

Avant de pouvoir utiliser cette commande, tu dois :

```bash
cd ~/documents/notes/
git init
git remote add origin https://github.com/ton_user/ton_repo.git
git branch -M main
```

Et configurer ton identité :

```bash
git config --global user.name "Ton Nom"
git config --global user.email "ton@mail.com"
```

---

## 🧠 Sécurité

Attention : les fichiers **non chiffrés** sont visibles dans le dépôt.  
Tu peux exclure certains fichiers avec un `.gitignore`.

---

## 💡 Conseil

Tu peux créer un **deuxième dépôt GitHub privé** pour ton journal personnel,  
et garder `my-md-diary` public pour le code.

---

Synchroniser, ce n’est pas s’exposer.  
C’est garder une trace, même en silence.

