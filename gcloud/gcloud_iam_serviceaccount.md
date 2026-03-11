# Cheat Sheet — `gcloud iam service-account`

Gestion des services accounts depuis la CLI **Google Cloud**.

## Lister les service accounts
```bash
gcloud iam service-accounts list
```

## Voir les détails d’un service account

```bash
gcloud iam service-accounts describe SERVICE_ACCOUNT_EMAIL
```

## Créer un service account

```bash
gcloud iam service-accounts create NAME
```

## Créer un service account avec description

```bash
gcloud iam service-accounts create NAME \
  --display-name="DISPLAY_NAME" \
  --description="DESCRIPTION"
```

## Supprimer un service account

```bash
gcloud iam service-accounts delete SERVICE_ACCOUNT_EMAIL
```

## Mettre à jour le display name

```bash
gcloud iam service-accounts update SERVICE_ACCOUNT_EMAIL \
  --display-name="DISPLAY_NAME"
```

## Créer une clé pour un service account

```bash
gcloud iam service-accounts keys create key.json \
  --iam-account=SERVICE_ACCOUNT_EMAIL
```

## Lister les clés d’un service account

```bash
gcloud iam service-accounts keys list \
  --iam-account=SERVICE_ACCOUNT_EMAIL
```

## Supprimer une clé

```bash
gcloud iam service-accounts keys delete KEY_ID \
  --iam-account=SERVICE_ACCOUNT_EMAIL
```

## Ajouter un rôle IAM à un service account sur un projet

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:SERVICE_ACCOUNT_EMAIL" \
  --role="roles/ROLE"
```

## Retirer un rôle IAM d’un service account

```bash
gcloud projects remove-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:SERVICE_ACCOUNT_EMAIL" \
  --role="roles/ROLE"
```

## Lister les rôles IAM d’un projet

```bash
gcloud projects get-iam-policy PROJECT_ID
```

## Authentification avec un service account

```bash
gcloud auth activate-service-account \
  --key-file=service-account.json
```