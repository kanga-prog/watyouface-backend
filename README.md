# WatYouFace — Backend

API Java/Spring Boot du projet **WatYouFace**, une application web communautaire combinant fil social, messagerie privée et marketplace. Projet présenté dans le cadre du titre professionnel Concepteur développeur d’applications (CDA, RNCP niveau 6).

[Frontend React](https://github.com/kanga-prog/watyouface-frontend) · [Dossier projet RNCP](docs/rncp/19_DOSSIER_PROJET_FINAL.md) · [Preuves et validation](docs/rncp/RNCP6_SOURCE_DE_VERITE.md)

## Fonctionnalités

- Comptes : inscription, connexion, profil, avatar, modification des données du compte.
- Fil social : publications, commentaires, mentions J’aime et médias.
- Messagerie : conversations privées et échanges en temps réel.
- Marketplace : annonces, cycle d’achat et de vente, transactions et portefeuille de démonstration ; aucun paiement bancaire réel.
- Administration : modération, contrôle des droits et opérations sur les crédits de démonstration.
- Données personnelles : export et suppression du compte, avec contrôles liés aux actions sensibles.

## Stack technique

| Domaine | Technologies |
| --- | --- |
| API | Java 17, Spring Boot 3.3.5, Spring MVC, REST |
| Sécurité | Spring Security, JWT (JJWT), BCrypt, CSRF, CORS |
| Temps réel | WebSocket, SockJS, STOMP |
| Persistance | PostgreSQL, Spring Data JPA, Hibernate, Flyway ; H2 pour le développement et certains tests |
| Tests | JUnit 5, Spring Boot Test, Spring Security Test, MockMvc |
| Déploiement | Maven Wrapper, Docker multi-stage, GitHub Actions, Railway |

## Architecture

Le projet repose sur deux applications distinctes, un frontend React et un backend Spring Boot. Le backend concentre les règles métier et l’autorisation ; la base de données n’est pas accessible directement depuis le navigateur.

```mermaid
flowchart LR
    UI["Frontend React"] -->|HTTP REST| API["Controllers"]
    UI -->|WebSocket / STOMP| WS["Chat et WebSocket"]
    API --> S["Services métier + sécurité"]
    WS --> S
    S --> R["Repositories JPA"]
    R --> P[("PostgreSQL")]
    S --> M["Stockage médias"]
```

Sous `src/main/java/com/watyouface/` :

| Dossier | Responsabilité |
| --- | --- |
| `controller/` | Endpoints REST et messages STOMP, gestion des erreurs |
| `service/` | Authentification, règles métier, modération et transactions |
| `repository/` | Accès aux données et requêtes JPA |
| `entity/`, `dto/` | Modèle relationnel et objets d’échange |
| `security/`, `config/` | Authentification, autorisation et configuration |
| `media/` | Stockage, validation et traitement des médias |

Les migrations versionnées sont dans [`src/main/resources/db/migration/`](src/main/resources/db/migration/).

## Démarrage local

Prérequis : JDK 17, Git, Bash (ou le wrapper Windows `mvnw.cmd`). Maven Wrapper est fourni. Pour un essai local sans PostgreSQL, le profil `dev` utilise H2 en mémoire par défaut et le port **8081**.

```bash
git clone https://github.com/kanga-prog/watyouface-backend.git
cd watyouface-backend
export JWT_SECRET="$(openssl rand -hex 32)" # secret de développement uniquement
export SPRING_PROFILES_ACTIVE=dev
./mvnw spring-boot:run
```

Depuis le frontend, configurer `VITE_API_BASE=http://localhost:8081` et `VITE_WS_URL=http://localhost:8081/ws`.

Pour tester sur PostgreSQL, créer une base **locale de test**, puis fournir `DB_URL` (URL JDBC), `DB_USERNAME`, `DB_PASSWORD` et `JWT_SECRET`, et utiliser le profil `local` (port 8080). Voir [la procédure Docker/Railway](docs/rncp/102_DOCKER_RAILWAY_BACKEND.md) et [les migrations](docs/rncp/103_MIGRATIONS_POSTGRESQL_PRODUCTION.md). Ne jamais utiliser des identifiants de production pour ces essais.

Exemple de vérification HTTP publique, en local uniquement :

```bash
curl -i http://localhost:8081/api/auth/csrf
```

L’API comporte notamment les familles `/api/auth`, `/api/users`, `/api/posts`, `/api/conversations`, `/api/marketplace` et `/api/admin`. Les routes protégées requièrent une session valide ; consulter [les contrats API](docs/rncp/53_CONTRATS_API.md) et le code des contrôleurs pour le détail.

## Sécurité applicative

- Session JWT stateless, cookie d’authentification HttpOnly et Secure en production ; protection CSRF des mutations et CORS par origine autorisée.
- Hachage BCrypt des mots de passe, limitation des tentatives de connexion, contrôle renforcé pour certaines actions sensibles (step-up).
- Contrôles de rôles USER/ADMIN et d’appartenance aux ressources, vérifications côté serveur pour prévenir les accès horizontaux non autorisés.
- Autorisation de la messagerie REST et STOMP ; validation des entrées et des uploads.
- Transitions de vente et opérations de portefeuille contrôlées dans la couche métier, tests PostgreSQL des transactions.
- Migration Flyway, configuration externalisée et secrets injectés par l’environnement.

Ces mesures sont documentées et testées sur des scénarios précis ; elles ne constituent pas une certification de sécurité ou de conformité RGPD. Voir [matrice de tests sécurité](docs/rncp/security-test-matrix.md), [analyse des menaces](docs/rncp/91_THREAT_MODEL.md) et [audit RGPD](docs/rncp/RGPD_AUDIT_WATYOUFACE.md).

## Tests et qualité

```bash
./mvnw clean test
docker build -t watyouface-backend:local .
```

Les tests couvrent notamment l’authentification cookie/CSRF, l’autorisation des posts et messages, les rôles, les transitions marketplace, les uploads, l’export et la suppression de compte. Les tests PostgreSQL conditionnels nécessitent une base de test et les quatre variables citées plus haut ; ils peuvent être ignorés si ces prérequis sont absents.

```bash
./mvnw -Dtest=PostgresPaymentIntegrationTests,PostgresAccountErasureIntegrationTests test
```

L'[index des preuves RNCP daté du 18 octobre 2026](docs/rncp/evidence/backend/BE-RNCP-01-final-evidence-index.txt) distingue tests exécutés et ignorés. Le [workflow du 4 novembre 2026](https://github.com/kanga-prog/watyouface-backend/actions/runs/41865158613) est enregistré comme réussi ; ces résultats historiques ne sont pas un nouveau passage des tests.

## CI/CD et exploitation

Le [workflow Backend CI](.github/workflows/backend-ci.yml) exécute les tests Maven et la construction Docker. Sur un push vers `main` après validation, il prévoit le déploiement Railway et un smoke test HTTP de l’API. Le [Dockerfile](Dockerfile) construit le JAR puis lance Java avec un utilisateur non-root après initialisation des permissions du volume de médias.

Les domaines configurés dans les workflows sont `https://api.watyouface.com` et `https://watyouface.com` ; leur disponibilité actuelle n’est pas attestée ici. Ne pas déclencher de déploiement à partir des commandes locales ci-dessus. L’état de production, la sauvegarde/restauration, l’observabilité et le rollback nécessitent des vérifications dédiées.

## Documentation projet

- [Vision, objectifs et périmètre](docs/rncp/02_VISION_OBJECTIFS.md)
- [Architecture et choix technologiques](docs/rncp/61_JUSTIFICATION_CHOIX_TECHNOLOGIQUES.md)
- [Modèle de données](docs/rncp/64_MCD.md) et [règles d’intégrité](docs/rncp/67_CONTRAINTES_INTEGRITE.md)
- [Mapping compétences CDA C1–C11](docs/rncp/23_MAPPING_C1_C11.md)
- [Code frontend et interface utilisateur](https://github.com/kanga-prog/watyouface-frontend)

Projet de portfolio de [Brice Kanga](https://github.com/kanga-prog), orienté développement sécurisé, AppSec et DevSecOps.
