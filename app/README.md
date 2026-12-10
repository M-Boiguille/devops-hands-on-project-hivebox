# APPLICATION v0.0.1

## Prérequis

Docker

## Utilisation

Build :

```bash
cd ./app
docker build -t hivebox:0.0.1
```

Rebuild (sans cache)

```bash
cd ./app
docker build --no-cache hivebox:0.0.1
```

Run :

```bash
cd ./app
docker run hivebox:0.0.1
```

Test :

Le run doit afficher de la version (v0.0.1)
