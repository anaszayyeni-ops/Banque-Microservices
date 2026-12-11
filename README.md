# Banque — application en microservices

Application bancaire découpée en microservices qui communiquent par API REST : gestion des clients et de leurs comptes.

## Architecture
| Service | Rôle | Port |
|---|---|---|
| `config-service` | Config Server (configuration centralisée) | 8888 |
| `discovery-service` | Annuaire Eureka | 8761 |
| `gateway-service` | API Gateway, point d'entrée unique | 8083 |
| `client-service` | Clients (nom, CIN, adresse) | 9096 |
| `compte-service` | Comptes (client, solde, type), appels via OpenFeign | 9097 |

## Technologies
Java 17 · Spring Boot 3.3 · Spring Cloud (Config, Eureka, Gateway, OpenFeign) · Spring Data JPA · MySQL · Docker Compose · Maven

## Auteur
Anas Zayeni · [LinkedIn](https://www.linkedin.com/in/anas-zayeni-6a70a3406/)
