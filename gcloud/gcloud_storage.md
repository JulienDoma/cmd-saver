## Lister les buckets
```bash
gcloud storage ls
```

## Lister les buckets d’un projet

```bash id="p3v9qn"
gcloud storage ls --project=PROJECT_ID
```

## Voir les détails d’un bucket

```bash id="y7k4rm"
gcloud storage buckets describe gs://BUCKET_NAME
```

## Créer un bucket

```bash id="n2w8hz"
gcloud storage buckets create gs://BUCKET_NAME
```

## Créer un bucket avec localisation et classe de stockage

```bash id="u6d1jc"
gcloud storage buckets create gs://BUCKET_NAME \
  --location=EU \
  --default-storage-class=STANDARD
```

## Supprimer un bucket

```bash id="r9f3xa"
gcloud storage buckets delete gs://BUCKET_NAME
```

## Lister les objets dans un bucket

```bash id="b5m0we"
gcloud storage ls gs://BUCKET_NAME
```

## Uploader un fichier

```bash id="c1z7ld"
gcloud storage cp fichier.txt gs://BUCKET_NAME/
```

## Uploader un dossier (récursif)

```bash id="k4q8sv"
gcloud storage cp --recursive dossier/ gs://BUCKET_NAME/
```

## Télécharger un fichier

```bash id="x8t2pa"
gcloud storage cp gs://BUCKET_NAME/fichier.txt .
```

## Télécharger un dossier

```bash id="d0n6ry"
gcloud storage cp --recursive gs://BUCKET_NAME/dossier/ .
```

## Copier un objet entre buckets

```bash id="m7h1gu"
gcloud storage cp gs://BUCKET1/fichier.txt gs://BUCKET2/
```

## Déplacer / renommer un objet

```bash id="s2l9vf"
gcloud storage mv gs://BUCKET_NAME/ancien.txt gs://BUCKET_NAME/nouveau.txt
```

## Supprimer un objet

```bash id="w3e5zb"
gcloud storage rm gs://BUCKET_NAME/fichier.txt
```

## Supprimer un dossier

```bash id="j6p2kx"
gcloud storage rm --recursive gs://BUCKET_NAME/dossier/
```

## Rendre un objet public

```bash id="h9q4td"
gcloud storage objects update gs://BUCKET_NAME/fichier.txt \
  --add-acl-grant=allUsers:R
```

## Rendre un bucket public

```bash id="v1c7bn"
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member=allUsers \
  --role=roles/storage.objectViewer
```

## Retirer accès public d’un bucket

```bash id="z8u3om"
gcloud storage buckets remove-iam-policy-binding gs://BUCKET_NAME \
  --member=allUsers \
  --role=roles/storage.objectViewer
```

## Voir les permissions IAM d’un bucket

```bash id="q5r8xl"
gcloud storage buckets get-iam-policy gs://BUCKET_NAME
```

## Ajouter un rôle IAM sur un bucket

```bash id="t2y6fw"
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member=user:EMAIL \
  --role=roles/storage.objectAdmin
```

## Retirer un rôle IAM sur un bucket

```bash id="e4n1dp"
gcloud storage buckets remove-iam-policy-binding gs://BUCKET_NAME \
  --member=user:EMAIL \
  --role=roles/storage.objectAdmin
```
