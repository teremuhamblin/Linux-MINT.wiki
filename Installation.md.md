📄 Page 1 — Installation.md (Préparation)

# Installation de Linux Mint — Préparation

Cette page décrit toutes les étapes nécessaires avant l’installation de Linux Mint : choix de l’édition, téléchargement de l’ISO, vérification d’intégrité et préparation du matériel.

---

## 1. Prérequis matériels

Linux Mint est léger et fonctionne sur la plupart des machines.  
Configuration minimale recommandée :

- 2 Go de RAM (4 Go recommandés)
- 20 Go d’espace disque (100 Go recommandés)
- Processeur 64 bits
- Connexion Internet (optionnelle mais recommandée)
- Clé USB de 4 Go minimum

---

## 2. Choisir l’édition de Linux Mint

Linux Mint existe en trois éditions :

### 🟢 Cinnamon (recommandée)
- Interface moderne et complète
- Édition principale du projet
- Idéale pour la plupart des utilisateurs

### 🟡 MATE
- Plus légère
- Très stable
- Inspirée de GNOME 2

### 🔵 Xfce
- Ultra‑légère
- Parfaite pour les machines anciennes

---

## 3. Télécharger l’image ISO

Téléchargement officiel :  
https://www.linuxmint.com/download.php

Choisir :
- L’édition (Cinnamon, MATE, Xfce)
- Le miroir le plus proche géographiquement

---

## 4. Vérifier l’intégrité de l’ISO

### 4.1. Vérification SHA256

Télécharger le fichier `.sha256` puis exécuter :

```bash
sha256sum linuxmint-21.3-cinnamon-64bit.iso

Comparer avec la valeur officielle.

4.2. Vérification GPG (optionnelle mais recommandée)

Télécharger :
- sha256sum.txt
- sha256sum.txt.gpg

Importer la clé :

`bash
gpg --keyserver hkps://keyserver.ubuntu.com --recv-key A25BAE09
`

Vérifier :

`bash
gpg --verify sha256sum.txt.gpg sha256sum.txt
`

---

5. Préparer la machine

5.1. Sauvegarder les données
Avant toute installation, sauvegarder les fichiers importants.

5.2. Vérifier le mode BIOS/UEFI
- Les machines récentes utilisent UEFI
- Les anciennes utilisent BIOS/Legacy

5.3. Désactiver Secure Boot (si nécessaire)
Linux Mint fonctionne avec Secure Boot, mais certains drivers (NVIDIA) peuvent poser problèmes.

---