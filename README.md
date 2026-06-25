# SAE - Gestion bancaire en microservices

Projet de gestion bancaire decoupe en microservices. Chaque API est un projet
Django/DRF separe avec sa propre base SQLite. L'interface web tape uniquement sur
les API via une passerelle. Authentification par JWT et droits selon le role
(client ou agent).

## Les services

- auth : connexion, creation du token JWT, gestion des roles
- account : les comptes et les soldes (+ credit/debit en interne)
- operation : depot / retrait / virement et la validation par l'agent
- log : journal des operations
- gateway : passerelle, le seul point d'entree pour le front (reverse proxy)
- web : l'interface (html/js servie par nginx)

Le navigateur parle a nginx (port 8080), nginx renvoie /api vers la gateway
(port 8000), et la gateway redirige vers le bon service.

## Lancer

Il faut Docker et Docker Compose. Ensuite :

  docker compose up --build

L'interface est sur http://localhost:8080
Les API directes sont sur http://localhost:8000 (pratique pour tester avec curl).

Au demarrage chaque service fait son migrate et son seed tout seul (entrypoint.sh),
donc les comptes de demo sont crees automatiquement.

## Comptes de demo

| identifiant | mot de passe | role   |
|-------------|--------------|--------|
| alice       | alice123     | client |
| bob         | bob123       | client |
| agent1      | agent1123    | agent  |

## Comment ça marche

Cote client : on voit ses comptes, on peut faire un depot (effet immediat), un
retrait ou un virement (qui partent en attente de validation).

Cote agent : onglet "A valider" pour valider ou refuser, "Comptes clients" pour
regarder les comptes d'un client par son id, et "Journal" pour les logs.

Pour la securite, auth signe un JWT avec une cle secrete partagee. Chaque service
revere lui-meme ce token (classe SharedJWTAuthentication dans api/auth.py) et
verifie le role avec des permissions DRF (IsClient / IsAgent). Les appels entre
services (credit/debit, ecriture des logs) sont proteges par un token interne
(X-Internal-Token) qui n'est jamais expose au front.

Pour le workflow : un depot est applique direct. Un retrait ou un virement sont
crees en "pending", et c'est l'agent qui valide. Le debit n'a lieu qu'a la
validation, et on verifie le solde a ce moment la (si pas assez d'argent ->
erreur 409, l'operation reste en attente).

## Quelques routes (via la gateway, prefixe /api)

- POST /api/auth/login : connexion, renvoie le token
- GET  /api/accounts/me : mes comptes (client)
- POST /api/operations : creer une operation (client)
- GET  /api/operations/me : mon historique (client)
- GET  /api/operations/pending : operations a valider (agent)
- POST /api/operations/{id}/validate : valider (agent)
- POST /api/operations/{id}/reject : refuser (agent)
- GET  /api/accounts?owner_id=X : comptes d'un client (agent)
- GET  /api/logs : le journal (agent)

## Arreter

  docker compose down        (les donnees restent)
  docker compose down -v     (efface aussi les bases)
