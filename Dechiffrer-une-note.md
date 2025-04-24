# 🔓 Déchiffrer une note

Tu as chiffré une pensée avec `--secure` ?  
Voici comment la retrouver, la relire, **en toute sécurité**.

---

## 🚀 Commande

```bash
./my-md-diary.sh --decrypt
```

ou plus court :

```bash
./my-md-diary.sh -D
```

---

## 📂 Ce que fait cette commande

1. Affiche les fichiers chiffrés disponibles (`*_secret.gpg`)
2. Te demande de **saisir le nom** (sans `.gpg`)
3. T’indique le fichier ciblé
4. Déchiffre la note dans le terminal

---

## 📦 Exemple

```bash
Fichiers disponibles :
2025-04-24_0147_secret.gpg

Nom du fichier (sans .gpg) : 2025-04-24_0147_secret
→ Fichier recherché : /mnt/c/Users/…/2025-04-24_0147_secret.gpg
Déchiffrement...
gpg: AES256.CFB encrypted data
gpg: encrypted with 1 passphrase
On faait un test d’encryption ???
```

---

## 💡 Astuce

Le mot de passe est demandé dans le **terminal** (pas de popup), grâce à `--pinentry-mode loopback`.

Si tu veux que GPG fonctionne bien sous **WSL**, vérifie que tu as dans `~/.gnupg/gpg.conf` :

```
use-agent
pinentry-mode loopback
```

---

Déchiffrer,  
ce n’est pas trahir une cachette.  
C’est la rouvrir avec amour.
