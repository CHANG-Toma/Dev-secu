# 01 - Analyse de risques (TaskFlow)

## 1. Inventaire des actifs

J'ai retenu les actifs ci-dessous, car c'est ce qui poserait le plus de probleme en cas de fuite, modification ou indisponibilite.

| # | Actif | Type | Localisation | Valeur | Proprietaire |
|---|---|---|---|---|---|
| A1 | Base de donnees `taskflow.db` | Donnee | `db/taskflow.db` | Critique | Dev/Ops |
| A2 | Mots de passe utilisateurs | Donnee sensible | table `users.password` | Critique | Metier |
| A3 | Tokens JWT | Secret auth | memoire serveur + client | Elevee | Dev |
| A4 | Variable `JWT_SECRET` | Secret | fichier `.env` | Critique | Dev |
| A5 | Fichiers uploades | Donnee utilisateur | dossier `uploads/` | Moyenne | Utilisateur |
| A6 | Code source API | Logiciel | dossier `server/` | Elevee | Equipe dev |

## 2. Surface d'attaque

J'ai liste les endpoints principaux pour separer clairement ce qui est public, ce qui doit etre authentifie, et ce qui est reserve admin.

| Endpoint | Methode | Acces | Donnees traitees |
|---|---|---|---|
| `/auth/register` | POST | Public | email, password |
| `/auth/login` | POST | Public | email, password |
| `/tasks` | GET | Auth | token JWT |
| `/tasks` | POST | Auth | title, content |
| `/tasks/:id` | PUT | Auth | id, title, content |
| `/tasks/:id` | DELETE | Auth | id |
| `/admin/users` | GET | Admin | infos utilisateurs |
| `/upload` | POST | Auth | fichier utilisateur |

## 3. Matrice de risques

J'utilise une echelle simple Impact (1-3) x Probabilite (1-3) pour prioriser.

| # | Menace | Impact (1-3) | Probabilite (1-3) | Score | Priorite | Module |
|---|---|---:|---:|---:|---|---|
| R1 | Mots de passe stockes en clair | 3 | 3 | 9 | P0 | M2 |
| R2 | JWT forgeable (secret faible) | 3 | 3 | 9 | P0 | M3 |
| R3 | Brute force sur `/auth/login` | 3 | 3 | 9 | P0 | M2 |
| R4 | IDOR sur `/tasks` (acces taches d'autrui) | 3 | 2 | 6 | P1 | M4 |
| R5 | Endpoint admin sans controle de role strict | 3 | 2 | 6 | P1 | M3 |
| R6 | Injection SQL possible sur routes taches | 3 | 2 | 6 | P1 | M4 |
| R7 | Upload sans validation suffisante | 2 | 2 | 4 | P2 | M5 |
| R8 | Headers de securite absents/incomplets | 1 | 3 | 3 | P2 | M5 |
| R9 | Erreurs techniques renvoyees au client | 2 | 3 | 6 | P1 | M6 |

## 4. Risques residuels

Ces risques ne sont pas ignores, ils sont reportes avec justification.

| # | Risque | Raison d'acceptation | Proprietaire | Reevaluation |
|---|---|---|---|---|
| RR1 | Pas de 2FA | Hors perimetre du module 1 | Etudiant | fin M7 |
| RR2 | Audit trail incomplet | Trop lourd a faire en meme temps que les corrections de base | Dev | prochain sprint |
| RR3 | Pas de WAF | Sujet infra hors cadre du TP local | Ops | avant prod |

## 5. Priorisation immediate

- A corriger d'abord: R1 et R3 (M2)
- Ensuite: R2 et R5 (M3)
- Puis: R4 et R6 (M4)
