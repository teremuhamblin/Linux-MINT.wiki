---

# 📄 **Page 2 — `Installation-USB.md` (Création du support USB)**

```markdown
# Création du support USB d’installation

Cette page explique comment créer une clé USB bootable pour installer Linux Mint.

---

## 1. Choisir l’outil de création

### 🟢 Mintstick (Linux Mint)
L’outil officiel, simple et fiable.

### 🟡 Rufus (Windows)
Très recommandé pour les systèmes UEFI.

### 🔵 Ventoy (Windows/Linux)
Permet de mettre plusieurs ISO sur une seule clé.

---

## 2. Création avec Mintstick (Linux)

1. Insérer la clé USB
2. Ouvrir **USB Image Writer**
3. Sélectionner l’ISO
4. Choisir la clé USB
5. Cliquer sur *Write*

---

## 3. Création avec Rufus (Windows)

1. Télécharger Rufus
2. Brancher la clé USB
3. Sélectionner l’ISO
4. Paramètres recommandés :
   - **Schéma de partition : GPT**
   - **Système cible : UEFI**
   - **Système de fichiers : FAT32**
5. Lancer l’écriture

---

## 4. Création avec Ventoy

1. Installer Ventoy sur la clé USB
2. Copier l’ISO directement sur la clé
3. Démarrer → choisir l’ISO dans le menu Ventoy

---

## 5. Mode BIOS vs UEFI

### UEFI (recommandé)
- Plus moderne
- Supporte Secure Boot
- Requis pour les disques GPT

### BIOS/Legacy
- Pour les machines anciennes
- Moins sécurisé

---

## 6. Live USB persistent (optionnel)

### Limites techniques
- FAT32 limite les fichiers à 4 Go
- Persistance basée sur `casper-rw` ou `overlayfs`
- Pas adaptée à un usage long terme

### Outils compatibles
- Ventoy (persistance configurable)
- mkusb

---

## 7. Étapes suivantes

➡️ [Installation du système](Installation-Systeme)