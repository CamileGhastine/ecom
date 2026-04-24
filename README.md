# Projet Symfony avec Docker (from scratch)

## Prérequis

* Docker
* Docker Compose
* Git

## Initialisation du projet

1. Créer votre dossier de travail :

```bash
mkdir mon-projet
cd mon-projet
```

Copier dans ce projet :
- le dossier docker
- le fichier docker-compose.yml

2. Initialiser Git :

```bash
git init
```

3. Initialisation de GitHub

- Créer un repo sur GitHub
- Lier le projet local :

```bash
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git add .
git commit -m "Initial commit"
git push -u origin main
```

2. Ajouter le socle Docker (docker/, docker-compose.yml, app/) puis :

```bash
docker-compose up -d --build
```

3. Installer Symfony dans le conteneur PHP :

```bash
docker exec -it encheres_php bash
composer create-project symfony/skeleton .
```

## Configuration

Modifier le fichier `.env` :

```
DATABASE_URL="mysql://user:pwd@mysql:3306/encheres"
```

Créer la base de données :

```bash
php bin/console doctrine:database:create
```

## Lancer le projet

* Application : http://localhost:8080
* PhpMyAdmin : http://localhost:8081
* MailHog : http://localhost:8025

## Initialisation GitHub

1. Créer un repo sur GitHub

2. Lier le projet local :

```bash
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git add .
git commit -m "Initial commit"
git push -u origin main
```

## Commandes utiles

Accéder au conteneur PHP :

```bash
docker exec -it encheres_php bash
```

Arrêter les conteneurs :

```bash
docker-compose down
```
