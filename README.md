# 🖥️ Projet Linux - Monitoring de site web

---

## 🔹 Description

Ce projet contient des **scripts Bash** pour surveiller la santé d’un site web et archiver automatiquement les logs quotidiens.  
Les scripts permettent :

- ✅ Vérifier la disponibilité et le temps de réponse d’un site web (`health.sh`)  
- ✅ Archiver les logs journaliers compressés (`archive.sh`)  
- ✅ Conserver un historique d’archivage (`archive_history.log`)  

---

## 📂 Structure du projet

projet_linux/
│
├── scripts/
│ ├── health.sh # Vérifie la santé du site
│ └── archive.sh # Archive les logs
│
├── website_health_logs/ # Dossier créé automatiquement par les scripts
└── README.md # Ce fichier


> ⚠️ Le dossier `website_health_logs/` est créé automatiquement et n’est pas versionné sur GitHub.

---

## ⚙️ Installation

1. Rendez les scripts exécutables :

```bash
chmod +x scripts/health.sh scripts/archive.sh
sudo apt install curl

▶️ Usage
Exécution manuelle

# Vérifier la santé du site
./scripts/health.sh

# Archiver les logs d'hier
./scripts/archive.sh

Automatisation avec cron
Vérification toutes les 5 minutes :

*/5 * * * * /home/adil/projet_linux/scripts/health.sh

🗂️ Historique des archives
Les logs et archives compressées se trouvent dans :

/home/adil/website_health_logs/


💡 Astuces
Tu peux personnaliser l’URL surveillée en modifiant la variable URL dans health.sh
Les logs sont horodatés pour faciliter le suivi de la performance
Pour désactiver l’archivage automatique, il suffit de commenter la ligne dans cron


✨ Projet prêt à être déployé et suivi automatiquement via cron.
