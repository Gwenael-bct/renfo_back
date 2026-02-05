# Guide de Démarrage Rapide - Backend AMA

## 🚀 Commandes essentielles

### Démarrer le projet
```bash
cd /home/gwen/Documents/cours/back_renfo
docker-compose up -d
```

### Créer un utilisateur admin
```bash
# 1. Hasher un mot de passe
docker exec -it ama_php php bin/console security:hash-password
# Entrez le mot de passe désiré (ex: admin123)
# Copiez le hash retourné

# 2. Insérer l'utilisateur en base
docker exec -it ama_db mysql -uama -pama ama
```

```sql
INSERT INTO user (email, roles, password) VALUES 
('admin@ama.com', '["ROLE_ADMIN"]', 'HASH_DU_MOT_DE_PASSE');
```

### Tester l'API REST

```bash
# Créer un module
curl -X POST http://localhost:8080/api/modules \
  -H "Content-Type: application/json" \
  -d '{"nom":"Module Symfony","description":"Premier module"}'

# Lister les modules
curl http://localhost:8080/api/modules

# Créer une question
curl -X POST http://localhost:8080/api/questions \
  -H "Content-Type: application/json" \
  -d '{"titre":"Qu est-ce que Symfony?","contenu":"Explication de Symfony","module":"/api/modules/1"}'

# Créer une réponse
curl -X POST http://localhost:8080/api/answers \
  -H "Content-Type: application/json" \
  -d '{"contenu":"Symfony est un framework PHP","question":"/api/questions/1"}'
```

### Accéder aux interfaces

- **API Documentation** : http://localhost:8080/api/docs
- **Admin EasyAdmin** : http://localhost:8080/admin
- **API Modules** : http://localhost:8080/api/modules
- **API Questions** : http://localhost:8080/api/questions
- **API Answers** : http://localhost:8080/api/answers

### Vérifier Redis

```bash
docker exec -it ama_redis redis-cli
KEYS *
TTL <key>
GET <key>
```

### Logs et debug

```bash
# Voir les logs PHP
docker-compose logs -f php

# Vider le cache
docker exec ama_php php bin/console cache:clear

# Lister les routes
docker exec ama_php php bin/console debug:router
```

## ✅ Fonctionnalités opérationnelles

- ✅ Docker (MySQL, Redis, PHP 8.4, Nginx)
- ✅ 4 entités : User, Module, Question, Answer
- ✅ Relations et index MySQL optimisés
- ✅ API REST complète (GET, POST, PUT, PATCH, DELETE)
- ✅ Cache Redis avec TTL (1h modules, 30min questions/answers)
- ✅ Validation automatique des données
- ✅ Admin EasyAdmin CRUD complet
- ✅ Sécurité avec JSON login API et form login Admin
