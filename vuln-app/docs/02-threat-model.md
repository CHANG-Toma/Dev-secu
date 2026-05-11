# 02 - Threat model STRIDE (TaskFlow)

J'ai applique STRIDE sur 3 zones critiques de l'application: auth, taches, admin.

## Composant 1 - Authentification (`/auth/register`, `/auth/login`)

| STRIDE | Menace identifiee | Probabilite | Impact | Priorite |
|---|---|---|---|---|
| S | Un attaquant usurpe une session avec un token JWT forge | Haute | Critique | P0 |
| T | Le contenu du token est modifie (role `user` -> `admin`) | Haute | Critique | P0 |
| R | Pas de traces exploitables des tentatives de connexion | Moyenne | Moyenne | P2 |
| I | Fuite d'infos sensibles dans les logs/messages d'erreur | Haute | Critique | P0 |
| D | Brute force possible sur `/auth/login` sans limite | Haute | Haute | P0 |
| E | Escalade de privilege via token manipule | Haute | Critique | P0 |

## Composant 2 - Gestion des taches (`/tasks`)

| STRIDE | Menace identifiee | Probabilite | Impact | Priorite |
|---|---|---|---|---|
| S | Utilisation d'un token vole pour agir comme un autre user | Moyenne | Haute | P1 |
| T | Modification d'une tache qui ne m'appartient pas (IDOR) | Haute | Haute | P0 |
| R | Suppression/modification sans historique fiable | Moyenne | Moyenne | P2 |
| I | Consultation de taches privees d'autres comptes | Haute | Haute | P1 |
| D | Spam de creation de taches (epuisement ressource) | Moyenne | Moyenne | P2 |
| E | Acces a des donnees de niveau superieur via IDs modifies | Moyenne | Haute | P1 |

## Composant 3 - Interface admin (`/admin/users`)

| STRIDE | Menace identifiee | Probabilite | Impact | Priorite |
|---|---|---|---|---|
| S | Acces admin sans vrai controle d'auth | Haute | Critique | P0 |
| T | Changement non autorise de roles utilisateurs | Moyenne | Critique | P1 |
| R | Actions admin non tracees de facon exploitable | Moyenne | Haute | P2 |
| I | Exposition de donnees sensibles des utilisateurs | Haute | Critique | P0 |
| D | Requetes admin massives qui degradent le service | Faible | Haute | P2 |
| E | Passage illegitime en admin via faille RBAC/JWT | Moyenne | Critique | P1 |

## Menaces prioritaires (P0)

- JWT forgeable ou secret JWT faible
- Brute force sur la connexion
- IDOR sur les taches
- Exposition/acces non protege sur endpoints admin

## Plan de traitement prevu

- M2: hash des mots de passe + rate limit + erreurs d'auth generiques
- M3: JWT robuste + controle des roles sur routes sensibles
- M4: verification d'autorisation objet par objet + validation stricte des entrees
