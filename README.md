# 🛡️ MalinAssur — Plateforme de Gestion d'Assurances (Java EE)

**MalinAssur** est une application web d'entreprise développée en **Java EE** (Servlets / JSP) et **Hibernate**, permettant de digitaliser la gestion d'une compagnie d'assurance. Elle propose trois espaces dédiés selon le profil utilisateur (**Client**, **Agent**, **Administrateur**) ainsi qu'un assistant conversationnel intelligent intégré.

> **Migration Spring Boot :** Une version modernisée de ce projet sous **Spring Boot** est disponible sur le dépôt suivant : [malakab395/MalinAssur-SpringBoot](https://github.com/malakab395/MalinAssur-SpringBoot.git).

---

## 📋 Table des matières

- [Fonctionnalités par rôle](#-fonctionnalités-par-rôle)
  - [Espace Commun & Sécurité](#-espace-commun--sécurité)
  - [Espace Client](#-espace-client)
  - [Espace Agent](#-espace-agent)
  - [Espace Administrateur](#-espace-administrateur)
- [Architecture & Stack Technique](#-architecture--stack-technique)
- [Base de données](#-base-de-données)
- [Structure du projet](#-structure-du-projet)
- [Installation et Démarrage](#-installation-et-démarrage)

---

## ✨ Fonctionnalités par rôle

### 🔐 Espace Commun & Sécurité
* **Authentification & Inscription** : Connexion sécurisée (`LoginServlet`), création de compte client (`RegisterServlet`) et déconnexion (`LogoutServlet`).
* **Contrôle d'accès par rôle (RBAC)** : Filtrage automatique des requêtes HTTP via `AuthFilter` redirigeant les utilisateurs selon leur rôle (`CLIENT`, `AGENT`, `ADMIN`) et bloquant les accès non autorisés.
* **Gestion documentaire** : Téléchargement sécurisé de pièces justificatives (`DocumentDownloadServlet`).
* **Vitrine publique** : Page d'accueil présentant les offres et services de MalinAssur (`home.jsp`).

### 👤 Espace Client
* **Tableau de bord personnalisé** (`ClientDashboardServlet`) : Vue d'ensemble des contrats actifs, sinistres en cours et paiements à venir.
* **Consultation des contrats & garanties** (`ClientContractServlet`, `GuaranteeServlet`) : Visualisation de la liste des contrats souscrits, détails des polices et garanties associées.
* **Déclaration et suivi des sinistres** (`ClientClaimServlet`) :
  * Formulaire de déclaration d'un nouveau sinistre avec dépôt de pièces justificatives (`SupportingDocument`).
  * Suivi de l'état d'avancement du dossier (`ClaimStatus`).
* **Gestion des paiements** (`ClientPaymentServlet`) : Consultation de l'historique des cotisations et règlement des échéances.
* **Assistant Virtuel (Chatbot IA)** (`ClientChatbotServlet`, `AssistantService`, `AssistantContextService`) : Agent conversationnel contextuel capable de répondre aux questions du client en s'appuyant sur ses propres contrats, garanties et sinistres.
* **Gestion du profil** (`ClientProfileServlet`) : Consultation et mise à jour des informations personnelles.

### 💼 Espace Agent
* **Tableau de bord opérationnel** (`dashboard.jsp`) : Suivi de l'activité quotidienne et des dossiers clients.
* **Gestion du portefeuille clients** (`AgentClientServlet`) : Consultation de la liste des assurés et de leurs informations.
* **Gestion des contrats** (`AgentContractServlet`) : Création de nouveaux contrats (`contract-form.jsp`), consultation des polices et gestion des garanties applicables.
* **Instruction des sinistres** (`AgentClaimServlet`) : Analyse des déclarations clients, vérification des pièces justificatives et mise à jour du statut des sinistres.
* **Suivi des encaissements** (`AgentPaymentServlet`) : Visualisation et gestion des paiements liés aux contrats.

### ⚙️ Espace Administrateur
* **Tableau de bord analytique & Statistiques** (`DashboardStatsServlet`, `StatisticsService`, `StatisticsDao`) : Visualisation des indicateurs clés de performance (KPI), évolution des souscriptions, sinistralité et revenus.
* **Gestion des utilisateurs** (`AdminUserServlet`, `UserAdminService`) : Création, modification, activation/désactivation et attribution des rôles (Clients, Agents, Administrateurs).
* **Configuration du catalogue produits** (`InsuranceTypeServlet`, `CatalogService`) : Paramétrage des types d'assurance (Auto, Habitation, Santé, etc.) et des garanties associées (`InsuranceTypeCoverage`).
* **Supervision globale** (`AdminContractServlet`, `AdminClaimServlet`) : Vue transverse et contrôle sur l'ensemble des contrats et des sinistres de la plateforme.

---

## 🛠️ Architecture & Stack Technique

Le projet suit une architecture **MVC (Modèle - Vue - Contrôleur)** structurée en couches :

* **Langage** : Java (JDK 8+)
* **Couche Web / Contrôleurs** : Java EE Servlets, JSP (JavaServer Pages), JSTL
* **Persistance / ORM** : Hibernate (`hibernate.cfg.xml`, `HibernateUtil`) avec pattern **DAO** (`BaseDao` et DAOs spécialisés)
* **Couche Métier** : Services dédiés (`*Service.java`) et gestion d'exceptions métier (`BusinessException`)
* **Base de données** : SQL (MySQL / PostgreSQL — scripts d'initialisation inclus)
* **Build & Dépendances** : Apache Maven (`pom.xml`)
* **Frontend** : HTML5, CSS3 (`style.css`, `contracts.css`), JavaScript (`login.js`)

---

## 🗄️ Base de données

Le schéma relationnel s'articule autour des entités principales suivantes :
* `app_user` : Utilisateurs et rôles (`CLIENT`, `AGENT`, `ADMIN`).
* `insurance_type` & `coverage` : Catalogue des produits d'assurance et des garanties (`insurance_type_coverage`).
* `contract` & `contract_coverage` : Contrats souscrits, statuts (`ContractStatus`) et garanties retenues.
* `claim` & `supporting_document` : Sinistres déclarés, statuts (`ClaimStatus`) et justificatifs joints.
* `payment` : Échéances, méthodes (`PaymentMethod`) et statuts de paiement (`PaymentStatus`).

Des scripts SQL prêts à l'emploi sont fournis dans le répertoire `/sql` ainsi qu'un script complet à la racine (`init_malinassur_db.sql`).

---

## 📁 Structure du projet

```text
JavaEE/
├── pom.xml                        # Configuration Maven et dépendances
├── init_malinassur_db.sql         # Script complet d'initialisation de la BDD
├── sql/                           # Scripts SQL découpés (schéma + données de test)
│   ├── 01_app_user.sql
│   ├── 02_contrats_produits.sql
│   ├── 03_sinistres_paiements.sql
│   └── 04_seed_data.sql
└── src/main/
    ├── java/fr/cytech/malinassur/
    │   ├── controller/contracts/  # Servlets et helpers liés aux contrats/garanties
    │   ├── dao/                   # Accès aux données (Hibernate)
    │   ├── dto/                   # Objets de transfert (Statistiques, résumés)
    │   ├── exception/             # Exceptions métier
    │   ├── filter/                # Filtres de sécurité (AuthFilter)
    │   ├── model/                 # Entités JPA/Hibernate et Enums
    │   ├── service/               # Logique métier et moteur du Chatbot
    │   ├── servlet/               # Servlets Auth, Client, Agent, Admin & Stats
    │   └── util/                  # Utilitaires (HibernateUtil)
    ├── resources/
    │   └── hibernate.cfg.xml      # Configuration de connexion Hibernate
    └── webapp/
        ├── css/                   # Feuilles de style
        ├── img/                   # Ressources graphiques (logo, arrière-plans)
        ├── js/                    # Scripts JavaScript côté client
        └── WEB-INF/views/         # Vues JSP organisées par rôle (admin, agent, client, common, includes)
```

---

## 🚀 Installation et Démarrage

### Prérequis
* **JDK 8** ou supérieur
* **Apache Maven**
* **Serveur d'applications Java EE** (Apache Tomcat 9+ recommandé)
* **Serveur de base de données SQL** (MySQL / MariaDB)

### Étapes d'installation

1. **Cloner le dépôt** :
   ```bash
   git clone https://github.com/snm-s/javaee.git
   cd javaee
   ```

2. **Initialiser la base de données** :
   Exécutez le script `init_malinassur_db.sql` (ou les fichiers du dossier `sql/` dans l'ordre `01` à `04`) sur votre serveur SQL pour créer les tables et charger les jeux de données de démonstration.

3. **Configurer la connexion Hibernate** :
   Modifiez le fichier `src/main/resources/hibernate.cfg.xml` avec vos identifiants de base de données (URL JDBC, utilisateur, mot de passe).

4. **Compiler le projet avec Maven** :
   ```bash
   mvn clean package
   ```
   Un fichier `.war` sera généré dans le dossier `target/`.

5. **Déployer sur le serveur** :
   Copiez le fichier `.war` dans le répertoire `webapps/` de votre serveur Tomcat et démarrez-le. L'application sera accessible à l'adresse :
   `http://localhost:8080/malinassur` (selon le nom du contexte configuré).

6. **Configuration de l'assistant IA**:

L'assistant IA de MalinAssur utilise l'API Gemini pour répondre aux questions des clients concernant leurs contrats, leurs garanties et leurs sinistres.

Pour utiliser l'assistant, il faut configurer la clé API communiquée en privé.

### Configuration sous Windows

1. Rechercher « Modifier les variables d'environnement pour votre compte » dans le menu Démarrer.
2. Dans les variables utilisateur, cliquer sur « Nouvelle ».
3. Renseigner les champs suivants :
   - Nom de la variable : `GEMINI_API_KEY`
   - Valeur de la variable : la clé API communiquée.
4. Valider puis redémarrer Eclipse et Tomcat.

L'assistant est ensuite accessible depuis l'espace client de MalinAssur.

La clé API ne doit pas être ajoutée au code source ni publiée sur GitHub.
