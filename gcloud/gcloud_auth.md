# Cheat Sheet — `gcloud auth`

Gestion de l'authentification dans la CLI **Google Cloud**.

## Connexion avec un compte utilisateur
```bash
gcloud auth login
```

## Connexion sans ouverture automatique du navigateur

```bash
gcloud auth login --no-launch-browser
```

## Lister les comptes authentifiés

```bash
gcloud auth list
```

## Définir le compte actif

```bash
gcloud config set account EMAIL
```

## Révoquer un compte

```bash
gcloud auth revoke EMAIL
```

## Révoquer toutes les authentifications

```bash
gcloud auth revoke --all
```

## Authentification pour Application Default Credentials (ADC)

```bash
gcloud auth application-default login
```

## Obtenir un access token ADC

```bash
gcloud auth application-default print-access-token
```

## Révoquer les credentials ADC

```bash
gcloud auth application-default revoke
```

## Obtenir un access token

```bash
gcloud auth print-access-token
```

## Obtenir un identity token

```bash
gcloud auth print-identity-token
```

## Authentification avec un service account

```bash
gcloud auth activate-service-account --key-file=service-account.json
```

## Authentification avec un service account et un projet

```bash
gcloud auth activate-service-account --key-file=service-account.json --project=PROJECT_ID
```

## Créer une clé pour un service account

```bash
gcloud iam service-accounts keys create key.json --iam-account=SERVICE_ACCOUNT_EMAIL
```

## Lister les service accounts

```bash
gcloud iam service-accounts list
```

## Lister les clés d’un service account

```bash
gcloud iam service-accounts keys list --iam-account=SERVICE_ACCOUNT_EMAIL
```

## Supprimer une clé d’un service account

```bash
gcloud iam service-accounts keys delete KEY_ID --iam-account=SERVICE_ACCOUNT_EMAIL
```

## Définir la variable pour Application Default Credentials

```bash
export GOOGLE_APPLICATION_CREDENTIALS="service-account.json"
```

## Vérifier la configuration actuelle

```bash
gcloud config list
```

