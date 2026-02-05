# Plan d'Implémentation - Backend Symfony 8 AMA

## Vue d'ensemble

Ce projet configure un backend Symfony 8 complet dans un environnement Docker avec :
- MySQL 8.0 pour la base de données
- Redis pour le cache
- API Platform pour les API REST
- EasyAdmin pour l'interface d'administration
- Authentification JSON pour les utilisateurs

---

## Phase 1 : Configuration Docker & MySQL ✓

### Problèmes résolus

1. **DATABASE_URL non injecté** - Ajout de l'environnement dans `docker-compose.yml`
2. **pdo_mysql déjà installé** - Le Dockerfile contient déjà l'installation
3. **Création de .env.local** - Fichier de configuration locale créé

### Fichiers modifiés

#### [MODIFY] [docker-compose.yml](file:///home/gwen/Documents/cours/back_renfo/docker-compose.yml)
- Ajout de `environment` au service PHP avec `DATABASE_URL` et `REDIS_URL`
- Ajout de la dépendance Redis

#### [NEW] [.env.local](file:///home/gwen/Documents/cours/back_renfo/symfony/.env.local)
- Configuration MySQL pour Docker
- Configuration Redis
- APP_SECRET défini

### Commandes à exécuter

```bash
# Naviguer vers le répertoire du projet
cd /home/gwen/Documents/cours/back_renfo

# Rebuild les conteneurs Docker
docker-compose down
docker-compose build --no-cache
docker-compose up -d

# Vérifier que les conteneurs fonctionnent
docker-compose ps

# Vérifier DATABASE_URL dans le conteneur PHP
docker exec ama_php printenv DATABASE_URL

# Installer les dépendances Composer dans le conteneur
docker exec ama_php composer install

# Créer la base de données
docker exec ama_php php bin/console doctrine:database:create

# Vérifier la connexion
docker exec ama_php php bin/console doctrine:query:sql "SELECT 1"
```

---

## Phase 2 : Entités et Base de Données

### Entités à créer

#### [NEW] [src/Entity/User.php](file:///home/gwen/Documents/cours/back_renfo/symfony/src/Entity/User.php)
- Propriétés : id, email, password (hashé), roles, createdAt
- Implémente `UserInterface` et `PasswordAuthenticatedUserInterface`
- Index sur `email` (unique)

#### [NEW] [src/Entity/Module.php](file:///home/gwen/Documents/cours/back_renfo/symfony/src/Entity/Module.php)
- Propriétés : id, nom, description, createdAt, updatedAt
- Relation OneToMany avec Question
- Index sur `nom`, `createdAt`

#### [NEW] [src/Entity/Question.php](file:///home/gwen/Documents/cours/back_renfo/symfony/src/Entity/Question.php)
- Propriétés : id, titre, contenu, createdAt, updatedAt
- Relation ManyToOne avec Module
- Relation OneToMany avec Answer
- Index sur `module_id`, `createdAt`

#### [NEW] [src/Entity/Answer.php](file:///home/gwen/Documents/cours/back_renfo/symfony/src/Entity/Answer.php)
- Propriétés : id, contenu, createdAt, updatedAt
- Relation ManyToOne avec Question
- Index sur `question_id`, `createdAt`

### Commandes de génération

```bash
# Générer l'entité User
docker exec -it ama_php php bin/console make:user

# Créer les autres entités (ou créer manuellement)
docker exec -it ama_php php bin/console make:entity Module
docker exec -it ama_php php bin/console make:entity Question
docker exec -it ama_php php bin/console make:entity Answer

# Générer la migration
docker exec ama_php php bin/console make:migration

# Appliquer la migration
docker exec ama_php php bin/console doctrine:migrations:migrate --no-interaction
```

---

## Phase 3 : API REST avec API Platform

### Configuration API Platform

API Platform est déjà installé (visible dans `composer.json`). Il faut ajouter les attributs aux entités.

### Modifications des entités

Ajouter les attributs `#[ApiResource]` à chaque entité avec :
- Operations : Get, GetCollection, Post, Put, Patch, Delete
- Pagination activée
- Filtres : recherche, tri, date
- Validation : contraintes Symfony Validator

### Exemple de configuration

```php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\Post;
use ApiPlatform\Metadata\Put;
use ApiPlatform\Metadata\Delete;

#[ApiResource(
    operations: [
        new Get(),
        new GetCollection(),
        new Post(),
        new Put(),
        new Delete()
    ]
)]
class Module { ... }
```

### Vérification

```bash
# Lister toutes les routes API
docker exec ama_php php bin/console debug:router | grep api
```

---

## Phase 4 : Cache Redis

### Dépendances à installer

```bash
# Installer le bundle Redis
docker exec ama_php composer require symfony/cache
docker exec ama_php composer require predis/predis
```

### Configuration

#### [MODIFY] [config/packages/cache.yaml](file:///home/gwen/Documents/cours/back_renfo/symfony/config/packages/cache.yaml)

Ajouter la configuration Redis avec pools et TTL.

### Utilisation dans les contrôleurs

Cacher les réponses GET avec `@Cache` ou via le service `CacheInterface`.

---

## Phase 5 : Authentification

### Configuration Security

#### [MODIFY] [config/packages/security.yaml](file:///home/gwen/Documents/cours/back_renfo/symfony/config/packages/security.yaml)

- Configurer le provider `entity` avec User
- Définir le firewall API avec `json_login`
- Configurer les rôles : ROLE_USER, ROLE_ADMIN
- Hash : bcrypt ou sodium

### Endpoint de login

Route : `POST /api/login`
- Body : `{"username": "email", "password": "password"}`
- Retour : JWT ou session

### Commandes

```bash
# Créer un utilisateur de test
docker exec ama_php php bin/console security:hash-password
```

---

## Phase 6 : Interface Admin (EasyAdmin)

### Installation

```bash
docker exec ama_php composer require easycorp/easyadmin-bundle
```

### Configuration

```bash
# Générer le dashboard
docker exec -it ama_php php bin/console make:admin:dashboard

# Générer les CRUD
docker exec -it ama_php php bin/console make:admin:crud
```

### Dashboards à créer

- ModuleCrudController
- QuestionCrudController
- AnswerCrudController
- UserCrudController

### Accès

URL : `http://localhost:8080/admin`

---

## Vérification finale

### Tests API REST

```bash
# Tester GET collection
curl http://localhost:8080/api/modules

# Tester POST
curl -X POST http://localhost:8080/api/modules \
  -H "Content-Type: application/json" \
  -d '{"nom":"Module Test","description":"Description test"}'
```

### Tests Cache Redis

```bash
# Se connecter à Redis
docker exec -it ama_redis redis-cli

# Lister les clés
KEYS *

# Voir une clé
GET <key>
```

### Tests MySQL

```bash
# Se connecter à MySQL
docker exec -it ama_db mysql -uama -pama ama

# Lister les tables
SHOW TABLES;

# Voir la structure
DESCRIBE module;
```

---

## Résumé des commandes principales

```bash
# 1. Lancer Docker
cd /home/gwen/Documents/cours/back_renfo
docker-compose down && docker-compose build --no-cache && docker-compose up -d

# 2. Créer la base
docker exec ama_php php bin/console doctrine:database:create

# 3. Créer les entités
# (via make:entity ou manuellement)

# 4. Migrations
docker exec ama_php php bin/console make:migration
docker exec ama_php php bin/console doctrine:migrations:migrate -n

# 5. Installer Redis et EasyAdmin
docker exec ama_php composer require symfony/cache predis/predis
docker exec ama_php composer require easycorp/easyadmin-bundle

# 6. Tester
curl http://localhost:8080/api/modules
```
