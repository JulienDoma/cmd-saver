## Lister les topics
```bash
gcloud pubsub topics list
```

## Créer un topic

```bash id="a7x3kd"
gcloud pubsub topics create TOPIC_NAME
```

## Supprimer un topic

```bash id="c4v8pl"
gcloud pubsub topics delete TOPIC_NAME
```

## Voir les détails d’un topic

```bash id="f2n6wr"
gcloud pubsub topics describe TOPIC_NAME
```

## Lister les subscriptions

```bash id="k9t1yb"
gcloud pubsub subscriptions list
```

## Créer une subscription pull

```bash id="p6d4jm"
gcloud pubsub subscriptions create SUB_NAME \
  --topic=TOPIC_NAME
```

## Créer une subscription push

```bash id="u3r7gx"
gcloud pubsub subscriptions create SUB_NAME \
  --topic=TOPIC_NAME \
  --push-endpoint=ENDPOINT_URL
```

## Supprimer une subscription

```bash id="z5w2ec"
gcloud pubsub subscriptions delete SUB_NAME
```

## Voir les détails d’une subscription

```bash id="h8q0vn"
gcloud pubsub subscriptions describe SUB_NAME
```

## Publier un message

```bash id="n1y6fa"
gcloud pubsub topics publish TOPIC_NAME \
  --message="hello world"
```

## Publier avec attributs

```bash id="s7l3op"
gcloud pubsub topics publish TOPIC_NAME \
  --message="hello" \
  --attribute=key=value
```

## Pull des messages (manuel)

```bash id="x4b9rt"
gcloud pubsub subscriptions pull SUB_NAME \
  --limit=10 \
  --auto-ack
```

## Pull sans auto-ack

```bash id="d2m5kj"
gcloud pubsub subscriptions pull SUB_NAME \
  --limit=10
```

## Ack manuel d’un message

```bash id="g6c8hs"
gcloud pubsub subscriptions acknowledge SUB_NAME \
  --ack-ids=ACK_ID
```

## Modifier le délai d’ack

```bash id="q3f1lz"
gcloud pubsub subscriptions update SUB_NAME \
  --ack-deadline=60
```

## Voir IAM d’un topic

```bash id="r9p4wu"
gcloud pubsub topics get-iam-policy TOPIC_NAME
```

## Ajouter un rôle IAM sur un topic

```bash id="t6v2nx"
gcloud pubsub topics add-iam-policy-binding TOPIC_NAME \
  --member=user:EMAIL \
  --role=roles/pubsub.publisher
```

## Voir IAM d’une subscription

```bash id="y1k7bd"
gcloud pubsub subscriptions get-iam-policy SUB_NAME
```

## Ajouter un rôle IAM sur une subscription

```bash id="w8z5ce"
gcloud pubsub subscriptions add-iam-policy-binding SUB_NAME \
  --member=user:EMAIL \
  --role=roles/pubsub.subscriber
```

