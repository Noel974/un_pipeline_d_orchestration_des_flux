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
### Mise en route 
Pour la mise en route de kestra il faut se connecterr uner fois connecté on tombe sur la dashboard on doit créer un flow 

le flow sera commposé d'un id, namespace, et task d
dans le task on peux voir plusieur id chaque id sera l'arbre sytématiqe de la structure voici a quoi ressemble une task 
## Lecture des fichiers sources avec Kestra

Ce workflow Kestra permet de charger les fichiers Excel ERP, Web et Liaison avec Python, puis d'afficher un aperçu des données ainsi que le nombre de lignes de chaque fichier.

```yaml
id: noel974
namespace: vin

tasks:
  - id: lire_fichiers_excel
    type: io.kestra.plugin.scripts.python.Script

    namespaceFiles:
      enabled: true

    beforeCommands:
      - pip install pandas openpyxl

    script: |
      import pandas as pd

      df_erp = pd.read_excel("Fichier_erp.xlsx")
      df_web = pd.read_excel("Fichier_web.xlsx")
      df_liaison = pd.read_excel("fichier_liaison.xlsx")

      print("=== ERP ===")
      print(df_erp.head())
      print(f"Nombre de lignes : {len(df_erp)}")

      print("\n=== WEB ===")
      print(df_web.head())
      print(f"Nombre de lignes : {len(df_web)}")

      print("\n=== LIAISON ===")
      print(df_liaison.head())
      print(f"Nombre de lignes : {len(df_liaison)}")
```
Pour la lectures des fichiers excels ou autre fichier il faudrait se rendre dans kestra dans la rubrique namspace 
<p align="center">
  <img src="assets/1.png" alt="namespace" width="500">
</p>

<p align="center">
  <em>Figure 1 :Namespace.</em>
</p>
puis se rentre dans 
<p align="center">
  <img src="assets/2.png" alt="namespacefile" width="500">
</p>

<p align="center">
  <em>Figure 1 :Namespacefile.</em>
</p>
et ajouter 
<p align="center">
  <img src="assets/3.png" alt="namespacefile" width="500">
</p>

<p align="center">
  <em>Figure 1 :ajouter les éléments besoin pour le projet .</em>
</p>