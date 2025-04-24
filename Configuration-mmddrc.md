# ⚙️ Configuration du fichier `.mmddrc`

Le fichier `~/.mmddrc` permet de personnaliser le comportement du script `mmdd.sh`.
Il est automatiquement chargé au démarrage, s’il existe.

---

## 📂 Emplacement recommandé

```bash
~/.mmddrc
```

Vous pouvez le copier depuis le dépôt :

```bash
cp .mmddrc ~/.mmddrc
```

---

## 🔧 Variables disponibles

### `JOURNAL_DIR`
Définit le dossier où seront enregistrées les notes :
```bash
JOURNAL_DIR="$HOME/documents/notes"
```
> ⚠️ Sur WSL, ce chemin est automatiquement redéfini vers `/mnt/c/Users/.../Documents/notes` si non précisé.

---

### `DIARY_EDITOR`
Choisissez l’éditeur utilisé pour la commande `-e` (édition du journal).
```bash
DIARY_EDITOR="vim"
# ou
DIARY_EDITOR="zettlr"
```
> Si Zettlr est détecté dans WSL, il sera lancé automatiquement (chemin hardcodé à adapter).

---

### `PASSPHRASE`
Passphrase utilisée pour chiffrer/déchiffrer les notes automatiquement.
```bash
PASSPHRASE="MotDePasseUltraSecret"
```
> 💡 Si vide, la passphrase vous sera demandée au moment du chiffrement/déchiffrement.

---

### `DEFAULT_ENCRYPT`
Permet de passer automatiquement en mode `-E` (chiffrement par défaut).
```bash
DEFAULT_ENCRYPT="yes"
```
> Toute note ajoutée via `./mmdd.sh "texte"` sera automatiquement chiffrée.

---

## 🔐 Conseils de sécurité
- Évitez de stocker la passphrase dans ce fichier sur des environnements partagés
- Protégez ce fichier avec :
```bash
chmod 600 ~/.mmddrc
```

---

## 📌 Exemple complet

```bash
JOURNAL_DIR="$HOME/documents/notes"
DIARY_EDITOR="vim"
PASSPHRASE="MaPhraseSûre"
DEFAULT_ENCRYPT="no"
```

---

> 🐇 Ce fichier est votre lien intime avec mmdd.sh : simple, lisible, sans dépendance.

