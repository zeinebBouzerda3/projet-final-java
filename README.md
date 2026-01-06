🏦 Digital Banking Application
📌 Description

Ce projet est une application de banque digitale développée avec Spring Boot pour le back-end et Angular pour le front-end.
Il permet de gérer des clients, des comptes bancaires, et des opérations financières (débit, crédit, transfert).
L’application est sécurisée à l’aide de Spring Security avec JWT (JSON Web Token) et intègre également un bot Telegram.

🛠️ Technologies utilisées
🔙 Back-end

Java 17

Spring Boot 3.2.x

Spring Security 6

JWT (OAuth2 Resource Server)

Spring Data JPA

Base de données H2 (en mémoire)

Maven

Telegram Bots Spring Boot Starter

🔜 Front-end

Angular

TypeScript

Bootstrap

🔐 Sécurité

Authentification basée sur JWT

API REST stateless

Endpoint public pour le login

Toutes les autres routes sont protégées

Gestion des rôles (USER)

📂 Architecture du projet (Back-end)
src/main/java
└── ma.mundia.springbankingbackend
    ├── security
    │   ├── SecurityConfig.java
    │   └── SecurityController.java
    ├── controllers
    ├── services
    ├── repositories
    └── entities

🔑 Authentification (JWT)
➤ Login

URL :

POST /auth/login


Paramètres :

username=admin
password=1234


Réponse :

{
  "access-token": "eyJhbGciOiJIUzUxMiJ9..."
}

➤ Accès aux API protégées

Ajouter le header HTTP :

Authorization: Bearer <TOKEN>

🧪 Base de données

Base H2 en mémoire

Console H2 accessible (si activée) :

http://localhost:8085/h2-console

🤖 Intégration Telegram

Le projet utilise :

telegrambots-spring-boot-starter


Cela permet d’intégrer un bot Telegram pour envoyer ou recevoir des notifications liées aux opérations bancaires.

🚀 Lancer le projet (Back-end)
Prérequis

Java 17

Maven

Node.js (pour Angular)

Commandes
mvn clean
mvn dependency:purge-local-repository
mvn clean install
mvn spring-boot:run


Le back-end démarre sur :

http://localhost:8085

🎨 Lancer le Front-end (Angular)
npm install
ng serve


Le front-end est accessible sur :

http://localhost:4200

🎓 Objectifs pédagogiques

Comprendre l’architecture REST

Mettre en place une sécurité JWT

Maîtriser Spring Security

Connecter un front-end Angular à un back-end sécurisé

Intégrer un service externe (Telegram)

👨‍💻 Auteur

Projet réalisé par : Zeineb bouzerda
Encadré dans le cadre d’un projet académique Java / Spring Boot.

✅ Conclusion

Ce projet illustre une application bancaire moderne, sécurisée, extensible et conforme aux bonnes pratiques du développement back-end avec Spring Boot et front-end avec Angular.
