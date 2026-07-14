# mettrez en place un pipeline d’orchestration complet avec Kestra pour un cas d’usage donné
## 👤 Auteur

Projet réalisé par **Noel Emmanuel**

* GitHub : https://github.com/Noel974
* LinkedIn : https://www.linkedin.com/in/Antoine-Noel/
* Email : [noelantoine974@outlook.fr](mailto:noelantoine974@outlook.fr)

---

# 📋 Sommaire

* [Introduction](#introduction)
* [Technologies utilisées](#technologies-utilisées)
* [Réalisation](#realisation)

---

# Introduction
concevez orchestrez implantez 

# Technologies utilisées
kestra
docker

# Réalisation
Mettre en place un pipeline d’orchestration complet avec Kestra pour un cas d’usage donné. 
Pour but de Construisez et testez une automatisation de transformation et analyse de données. 
Les données sont transmit dans un dossier zip et installer a la racine du projet 


## Installation kestra 
Installation kestra via commande 
```bash 
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/kestra-io/kestra/develop/docker-compose.yml" -OutFile "docker-compose.yml"
```
puis lancer l'installation 
```bash
docker compose up -d
```
et de faire la vérification via la commande 
```bash 
docker ps

```
## Mise en route kestra 
Une fois l'installation terminé rendez vous sur ("http://localhost:8080/")

## Journal de bord
Le journal de bord sera mon rapport systématiquement de mon travail. Une documentation de progression, les étapes franchies, les défis rencontrés, et les solutions trouvées. 

### Topologie 
```mermaid
flowchart TD

    A[lire_fichiers_excel]
    B[convertir_en_csv]
    C[dedoublonnage_vins]
    D[suppression_doublons]
    E[fusion_systemes]
    F[identification_vins]
    G[chiffre_affaires]
    H[extraction_vins_prestige]
    I[extraction_vins_ordinaires]
   


    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```