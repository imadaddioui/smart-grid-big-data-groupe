# Réseau électrique intelligent — Smart Grid (Big Data)

Projet de groupe ISSE-03 — Master 2 IISE, Université Ibn Zohr
Chaîne Big Data pour compteurs intelligents : ingestion Kafka, Lakehouse Hudi (Bronze / Silver / Gold), traitements Spark, orchestration Airflow et tableau de bord.

## Chaîne
```
Simulateur → MQTT (Mosquitto) → passerelle → Kafka (topic `releves`)
  → Spark / Hudi Bronze → Spark / Hudi Silver → Spark Gold (SQL, DataFrames, MLlib KMeans, anomalies)
  → Airflow → Tableau de bord
```

## Tâches et équipe
| Tâche | Contenu | Responsable | État |
|---|---|---|---|
| Tâche 1 | Ingestion Kafka — simulateur, passerelle MQTT → Kafka | **Nada Bermil** | ✅ Poussée — voir `README_tache1.md` |
| Tâche 2 | Data Lake / Lakehouse Hudi — Bronze & Silver | **Ilhame Benazzouz** | ✅ Poussée — voir `README_lakehouse.md` |
| Tâche 3 | Traitements Spark — Gold : Spark SQL, DataFrames, MLlib KMeans, anomalies | **Imad Addioui** (appui : Youness Ezzaidy) | ✅ Poussée — voir `README_tache3.md` |
| Tâche 4 | Orchestration Airflow + tableau de bord | **Asmae Nassif** | ✅ Poussée — voir `README_tache4.md` |
| Rapport & présentation | Rapport final et support de soutenance | **Youness Ezzaidy** | En préparation |

## Technologies
- **Ingestion :** MQTT (Mosquitto), Apache Kafka
- **Big Data :** Apache Spark 3.5.1 (DataFrames, Spark SQL, MLlib), Apache Hudi 0.15.0, MinIO (S3)
- **Orchestration :** Apache Airflow
- **Tableau de bord :** Streamlit, PostgreSQL
- **Déploiement :** Docker Compose (un seul fichier `docker-compose.yml`)

## Données
Smart Meters in London (Kaggle) : 48 compteurs, 3 jours (1–3 janvier 2013), 6 912 relevés.
Le fichier `data/block_0.csv` (57 Mo) n'est pas poussé sur GitHub ; il doit être téléchargé depuis Kaggle et placé dans `data/`.

## Résultats obtenus (pipeline complet, en local)
6 912 messages Kafka, 6 912 lignes Silver, Gold : 3 jours / 48 profils / 117 anomalies.

## Auteurs
Nada Bermil, Ilhame Benazzouz, Imad Addioui, Asmae Nassif et Youness Ezzaidy — Master 2 IISE
