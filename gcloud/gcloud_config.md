# Cheat Sheet — `gcloud config configurations`

Gestion des configurations multiples dans la CLI **Google Cloud**.

## Voir les configurations existantes

```bash
gcloud config configurations list
```

Affiche toutes les configurations disponibles et indique celle active.


## Voir la configuration active

```bash
gcloud config configurations describe
```


## Créer une nouvelle configuration

```bash
gcloud config configurations create NAME
```

## Activer une configuration

```bash
gcloud config configurations activate NAME
```

## Renommer une configuration

```bash
gcloud config configurations rename OLD NEW
```

## Supprimer une configuration

```bash
gcloud config configurations delete NAME
```

# Cheat Sheet — `gcloud config`

Gestion d'une configuration dans la CLI **Google Cloud**.

## Vérifier les propriétés de la configuration active

```bash
gcloud config list
```

## Modifier une propriété dans la configuration active

```bash
gcloud config set PROPRIETE VALEUR
```

Exemples :

```bash
gcloud config set project mon-projet
gcloud config set compute/region europe-west1
gcloud config set compute/zone europe-west1-b
```

## Voir une propriété spécifique

```bash
gcloud config get-value PROPRIETE
```

Exemple :

```bash
gcloud config get-value project
```

## Désactiver une propriété

```bash
gcloud config unset PROPRIETE
```

Exemple :

```bash
gcloud config unset compute/zone
```
