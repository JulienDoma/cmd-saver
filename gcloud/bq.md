## Lister les datasets
```bash
bq ls
```

## Lister les datasets d’un projet

```bash id="6k1n2x"
bq ls --project_id=PROJECT_ID
```

## Voir les détails d’un dataset

```bash id="b3m8cf"
bq show DATASET
```

## Créer un dataset

```bash id="h7q2pz"
bq mk DATASET
```

## Créer un dataset avec localisation

```bash id="9x0lq1"
bq mk --location=EU DATASET
```

## Supprimer un dataset

```bash id="t5wz8n"
bq rm -r -f DATASET
```

## Lister les tables d’un dataset

```bash id="d8c4yr"
bq ls DATASET
```

## Voir les détails d’une table

```bash id="m2v9sk"
bq show DATASET.TABLE
```

## Créer une table vide

```bash id="w7r1eh"
bq mk --table DATASET.TABLE SCHEMA
```

## Créer une table depuis un fichier JSON schema

```bash id="p4j6tx"
bq mk --table DATASET.TABLE schema.json
```

## Supprimer une table

```bash id="z3n0fd"
bq rm -f DATASET.TABLE
```

## Charger des données depuis un fichier local

```bash id="c9v2qa"
bq load DATASET.TABLE fichier.csv
```

## Charger des données avec format explicite

```bash id="e1x7lb"
bq load --source_format=CSV DATASET.TABLE fichier.csv
```

## Charger depuis Google Cloud Storage

```bash id="q8y5dm"
bq load DATASET.TABLE gs://BUCKET/fichier.csv
```

## Exporter une table vers Google Cloud Storage

```bash id="r6k3pu"
bq extract DATASET.TABLE gs://BUCKET/output.csv
```

## Lancer une requête SQL

```bash id="s0f8zn"
bq query "SELECT * FROM DATASET.TABLE LIMIT 10"
```

## Lancer une requête en SQL standard

```bash id="u4g9wh"
bq query --use_legacy_sql=false "SELECT * FROM DATASET.TABLE LIMIT 10"
```

## Sauvegarder le résultat d’une requête dans une table

```bash id="v2y1ox"
bq query --destination_table=DATASET.NEW_TABLE \
  --use_legacy_sql=false \
  "SELECT * FROM DATASET.TABLE"
```

## Copier une table

```bash id="n7d4jc"
bq cp DATASET.SOURCE_TABLE DATASET.DEST_TABLE
```

## Déplacer une table

```bash id="a5m2re"
bq mv DATASET.SOURCE_TABLE DATASET.DEST_TABLE
```

## Mettre à jour une table (expiration)

```bash id="x1z8lv"
bq update --expiration 3600 DATASET.TABLE
```


