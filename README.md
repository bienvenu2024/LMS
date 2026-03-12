# LMSLMS Intelligent – WAU
🎓 Description

LMS Intelligent – WAU est une plateforme Learning Management System (LMS) conçue pour soutenir l’enseignement hybride (présentiel et en ligne) au sein de WAU.

Cette plateforme permet aux enseignants de créer et gérer des cours en ligne, aux étudiants d’accéder aux contenus pédagogiques, et à l’administration de suivre l’évolution des formations grâce à des outils d’analyse et d’automatisation.

L’objectif est d’améliorer l’expérience d’apprentissage en combinant technologies numériques, collaboration en ligne et pédagogie interactive.

🎯 Objectifs du projet

Faciliter l’apprentissage à distance et hybride

Centraliser les ressources pédagogiques

Améliorer l’interaction entre enseignants et étudiants

Automatiser certaines tâches pédagogiques

Suivre la progression des apprenants

🚀 Fonctionnalités principales
🔐 Authentification et gestion des comptes

Inscription et connexion sécurisées

Gestion des rôles (Administrateur, Enseignant, Étudiant)

Réinitialisation de mot de passe

📚 Gestion des cours

Création et gestion de cours

Organisation par modules et chapitres

Publication de ressources pédagogiques

🎥 Contenus pédagogiques

Upload de vidéos et documents

Support PDF, présentations, images

Intégration de contenus multimédias

📝 Gestion des évaluations

Création de quiz et examens

Soumission de devoirs

Correction et notation

💬 Communication et collaboration

Forum de discussion

Messagerie entre enseignants et étudiants

Notifications des activités

📊 Suivi des performances

Tableau de bord étudiant

Statistiques de progression

Analyse des résultats

🤖 Fonctionnalités intelligentes (optionnelles)

Recommandation de contenu pédagogique

Analyse des performances des étudiants

Suggestions personnalisées d’apprentissage

🏗️ Architecture du projet

Le projet suit une architecture basée sur Laravel MVC.

LMS-WAU/
│
├── backend/
│   ├── app/
│   │   ├── Models/
│   │   ├── Http/
│   │   │   ├── Controllers/
│   │   │   └── Middleware/
│   │   ├── Services/
│   │   └── Policies/
│   │
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   │
│   ├── resources/
│   │   ├── views/        # Blade templates
│   │   ├── css/
│   │   └── js/
│   │
│   ├── routes/
│   │   ├── web.php
│   │   └── api.php
│   │
│   └── public/
│
├── docs/
│   └── architecture.md
│
└── README.md
🛠️ Stack technologique
Backend

PHP

Laravel

Frontend

Blade

TailwindCSS

Alpine.js (optionnel)

Base de données

MySQL

Gestion de version

Git

GitHub

⚙️ Installation du projet
1️⃣ Cloner le projet
git clone https://github.com/USERNAME/LMS-WAU.git
cd LMS-WAU
2️⃣ Installer les dépendances backend

Entrer dans le dossier backend :

cd backend
composer install
3️⃣ Configurer les variables d'environnement

Copier le fichier .env :

cp .env.example .env

Configurer la base de données dans .env :

DB_DATABASE=lms_wau
DB_USERNAME=root
DB_PASSWORD=
4️⃣ Générer la clé de l'application
php artisan key:generate
5️⃣ Installer les dépendances frontend
npm install
6️⃣ Compiler les assets
npm run dev
7️⃣ Lancer les migrations
php artisan migrate
8️⃣ Lancer le serveur
php artisan serve

L'application sera accessible sur :

http://127.0.0.1:8000
👨‍💻 Workflow Git (travail en équipe)

Le projet utilise une stratégie de branches :

main
│
develop
│
feature/*
Branches principales

main → version stable en production

develop → branche de développement

Branches de fonctionnalités

Chaque fonctionnalité doit être développée dans une branche dédiée :

feature/authentication
feature/course-management
feature/video-upload
feature/quiz-system
feature/student-dashboard
Exemple de workflow

Créer une nouvelle branche :

git checkout develop
git checkout -b feature/course-management

Commit :

git add .
git commit -m "Add course management feature"

Push :

git push origin feature/course-management

Créer ensuite une Pull Request sur GitHub.

📊 Organisation du projet

Les tâches sont gérées via :

Issues GitHub

Pull Requests

Code Reviews

Kanban Board

👥 Équipe du projet

Chef de projet / Lead Developer

Développeur Backend

Développeur Frontend

Concepteurs pédagogiques

📄 Licence

Ce projet est distribué sous licence MIT.
