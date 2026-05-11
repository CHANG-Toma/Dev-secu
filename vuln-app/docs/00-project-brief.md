# 00 - Project brief (M1)

## Contexte
Pour ce cours, j'ai choisi le parcours B et je travaille sur l'application vulnerable fournie dans `vuln-app` (TaskFlow). L'application tourne en local sur `http://localhost:3000`.

## Ce que je dois faire dans le module 1
L'objectif du M1 est surtout de cadrer proprement avant les corrections techniques:
- definir le perimetre de l'audit;
- identifier les actifs importants;
- preparer un premier threat model STRIDE;
- prioriser les risques pour savoir quoi traiter en M2/M3/M4.

## Perimetre retenu
Dans cette premiere etape, je me concentre sur:
- l'authentification (`/auth/register`, `/auth/login`);
- la gestion des taches (`/tasks`, `/tasks/:id`);
- l'acces admin (`/admin/users`);
- l'upload de contenu utilisateur (`/upload`).

## Stack observee
- Node.js
- Express
- SQLite
- Git pour le suivi des changements

## Limites assumees a ce stade
- Je ne corrige pas encore toutes les failles dans ce document (les corrections arrivent a partir de M2).
- Le projet reste un TP local, pas de deploiement public.

## Livrables M1 vises
- `docs/01-risk-analysis.md`
- `docs/02-threat-model.md`
- initialisation repo propre (`.gitignore` + `.env.example`)
