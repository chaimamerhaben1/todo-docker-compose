# Déploiement d'une application Flask + PostgreSQL avec Docker Compose

## 1. Présentation et architecture
Ce projet conteneurise une application web de gestion de tâches (**Flask**) connectée à une base de données relationnelle (**PostgreSQL**) via **Docker Compose** :
- **Service `web` (`todo_flask_web`)** : Application Python/Flask exposée sur `http://localhost:5000`.
- **Service `db` (`todo_postgres`)** : Base de données PostgreSQL 16 avec stockage persistant via le volume nommé `pgdata` monté sur `/var/lib/postgresql/data`.
- **Réseau (`app_network`)** : Réseau bridge dédié permettant au conteneur `web` de communiquer avec la base de données via le nom d'hôte `db`.

## 2. Structure du projet
```text
todo-Docker-compose/
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── templates/
│       └── index.html
├── Dockerfile
├── docker-compose.yml
├── .env
└── README.md
```

## 3. Configuration des variables d'environnement (`.env`)
Les paramètres de connexion et de port sont externalisés dans le fichier `.env` à la racine du projet :
- `POSTGRES_DB` : nom de la base de données (`taskdb`)
- `POSTGRES_USER` : utilisateur PostgreSQL (`taskuser`)
- `POSTGRES_PASSWORD` : mot de passe de la base (`taskpassword`)
- `POSTGRES_HOST` : nom du service base de données (`db`)
- `POSTGRES_PORT` : port PostgreSQL (`5432`)
- `FLASK_PORT` : port d'exposition de l'application web (`5000`)

## 4. Installation et lancement
1. Ouvrir un terminal dans le dossier `todo-Docker-compose`.
2. Construire les images et démarrer les conteneurs en arrière-plan :
   ```bash
   docker compose up -d --build
   ```
3. Vérifier l'état des conteneurs :
   ```bash
   docker compose ps
   ```

## 5. Accès à l'application
Ouvrir un navigateur web et accéder à l'adresse :
`http://localhost:5000`

## 6. Test de persistance des données
1. Ajouter une ou plusieurs tâches depuis l'interface web sur `http://localhost:5000`.
2. Arrêter et supprimer les conteneurs (sans `-v` afin de conserver le volume `pgdata`) :
   ```bash
   docker compose down
   ```
3. Redémarrer l'application :
   ```bash
   docker compose up -d
   ```
4. Recharger `http://localhost:5000` : les tâches enregistrées avant l'arrêt sont toujours disponibles.

## 7. Commandes utiles
- Consulter les logs en direct : `docker compose logs -f`
- Arrêter et supprimer conteneurs + volume de données : `docker compose down -v`