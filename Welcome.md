# 📚 PAF – Plateforme d’Apprentissage et de Formation

La **PAF (Plateforme d’Apprentissage et de Formation)** est une application web développée par l’ADRAR pour centraliser, diffuser et suivre les formations.  
Elle a pour vocation d’offrir un environnement simple, moderne et collaboratif, à la fois pour les **apprenants** et les **formateurs**.

---

## 🚀 Objectifs de la PAF

- Offrir un espace unique pour les parcours de formation (santé, social, numérique…).
- Faciliter l’accès aux cours, ressources pédagogiques et activités interactives.
- Permettre un suivi individualisé des apprenants.
- Fournir aux formateurs des outils de gestion de cohortes et de suivi pédagogique.
- Favoriser l’innovation pédagogique (quiz, chat en temps réel, ressources multimédia…).

---

## 🛠️ Technologies utilisées

- **Backend** : PHP 8.2 / Symfony 7.1  
- **Base de données** : MySQL  
- **Frontend** : Twig + Bootstrap 5  
- **API** : REST + WebSocket sécurisé (`wss://ws.jem-formation.fr`)  
- **Hébergement** : Serveur dédié Debian (Nginx + PHP-FPM)  
- **Certificats SSL** : Let’s Encrypt  
- **Versionnement** : GitHub (branche `dev`, `preprod`, `prod`)  

---

## 📂 Structure du projet
```bash
autoformation/
├── config/ # Configuration Symfony
├── public/ # Point d’entrée web (index.php, assets compilés…)
├── src/ # Code source (contrôleurs, entités, services…)
├── templates/ # Vues Twig
├── migrations/ # Migrations Doctrine
├── docker/ # Config Docker (PHP, MySQL, etc.)
└── tests/ # Tests unitaires et E2E
```

---

## ⚙️ Installation

### 1. Prérequis
- PHP >= 8.2 avec extensions : `pdo_mysql`, `curl`, `mbstring`
- Composer >= 2.6
- Node.js >= 20 + npm
- MySQL >= 9.0
- Docker (optionnel, pour le déploiement containerisé)

### 2. Installation locale

```bash
# Cloner le dépôt
git clone https://github.com/marceau07/autoformation.git
cd autoformation

# Installer les dépendances PHP
composer install

# Installer les dépendances JS
npm install && npm run build

# Lancer les migrations
php bin/console doctrine:migrations:migrate

# Démarrer le serveur Symfony
symfony serve -d
```
L’application est alors accessible sur http://localhost:8000/

---

## 🌐 Déploiement
### Environnement

dev → En local

preprod → https://preprod.jem-formation.fr

prod → https://jem-formation.fr

### Avec Docker
`docker compose up -d`

---

## 👥 Contribuer

1. Forker le projet

2. Créer une branche (feature/ma-fonctionnalite)

3. Committer (git commit -m "Ajout de ma fonctionnalité")

4. Pousser (git push origin feature/ma-fonctionnalite)

5. Ouvrir une Pull Request

_**Merci de respecter les conventions de commits et d’ajouter des tests unitaires si nécessaire.**_

---

## 📖 Fonctionnalités principales

- Authentification avec gestion des rôles (formateur, apprenant, admin).

- Gestion des cohortes et des groupes.

- Modules de cours et progression individuelle.

- Quiz interactifs et évaluations formatives.

- Intégration de ressources multimédia (PDF, vidéos, slides).

- Suivi andragogique et reporting.

---

## 📊 Diagrammes
![Diagramme de l'application](https://i.ibb.co/R40Z4xHT/diagram.png)

---

## ❓ FAQ

- Mon serveur Symfony refuse les connexions HTTPS en local.
Utiliser symfony serve qui gère un certificat local, ou configurer Nginx avec Let’s Encrypt.

- La base de données ne se connecte pas.
Vérifier vos identifiants dans .env :

`DATABASE_URL="mysql://user:password@127.0.0.1:3306/autoformation"`

---

## 📌 Licence

Projet développé par Marceau RODRIGUES.