
📄 Page 4 — Post-Installation.md (Post‑installation)

`markdown

Post-installation de Linux Mint

Après l’installation, quelques étapes permettent d’optimiser et sécuriser le système.

---

1. Mettre à jour le système

Ouvrir le gestionnaire de mises à jour ou exécuter :

`bash
sudo apt update && sudo apt upgrade -y
`

---

2. Installer les codecs multimédia

Si non installés pendant l’installation :

`bash
sudo apt install mint-meta-codecs
`

---

3. Installer les drivers propriétaires (NVIDIA)

Ouvrir :
Menu → Administration → Gestionnaire de pilotes

Recommandé pour :
- Jeux
- Applications 3D
- Performances GPU

---

4. Configurer le pare-feu

`bash
sudo ufw enable
`

---

5. Activer Timeshift (snapshots système)

1. Ouvrir Timeshift
2. Choisir RSYNC ou BTRFS
3. Configurer les snapshots automatiques

---

6. Installer les logiciels essentiels

Exemples :

`bash
sudo apt install vlc gimp thunderbird
`

---

7. Configurer Flatpak (Flathub)

`bash
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
`

---

8. Nettoyage du système

`bash
sudo apt autoremove
sudo apt clean
`

---

9. Étapes suivantes

➡️ [Il semble que le résultat n’était pas sûr à afficher. Changeons un peu et essayons autre chose !]
`

---

🎯 SECTION INSTALLATION — TERMINÉE

