---
name: cycle-dev
description: Cycle de développement T1 à T11 à suivre dans tout dépôt, pour tout lot, fonctionnalité ou correctif (démarrage, reprise, revue, performance, parité, publication).
---

# Cycle de développement T1 à T11

Suivre les étapes dans l'ordre.

## Dépôt nouveau ou existant

Le déterminer avant T1, en regardant le code et l'historique git. En cas de doute, demander.

**Dépôt nouveau** (pas encore de comportement de référence) : avant le premier lot, proposer au propriétaire puis mettre en place le fichier d'instructions (`AGENTS.md` ou `CLAUDE.md`), les commandes de format, lint, tests et audit, la CI et le fichier d'état. Ensuite, pour ce premier lot :

- T1 : inventorier les besoins, contrats attendus et consommateurs prévus, à la place de la comparaison avec la référence.
- T3 : les tests partent de la spécification.
- T7 : sans objet tant qu'aucune version de référence n'existe.
- T11 : sans dépôt distant ou sans CI, le signaler au lieu de déclarer « vert ».

**Dépôt existant** : appliquer le cycle tel quel.

## Avant de commencer

Lire les instructions du dépôt (`AGENTS.md`, `CLAUDE.md` ou équivalent) et sa CI pour connaître : la référence (par défaut `origin/main`), les commandes de format, lint, tests et audit des dépendances, les services réels requis, le fichier d'état (par défaut `etat-cycle.md`) et les documents à tenir. Si une information manque et ne se déduit pas du dépôt, la demander. Ne pas inventer de commande.

Une « surface » est tout ce dont le comportement est observable : route, commande, écran, événement, API publique.

| État | Action | Preuve de sortie |
|---|---|---|
| T1 Inventaire | Comparer chaque surface touchée à la référence (fichier:ligne) et à ses consommateurs ; préparer les requêtes ou scénarios de vérification | SHA de référence noté ; aucune case inconnue |
| T2 Plan | Dans le fichier d'état : périmètre, contrat de chaque surface, écarts voulus, tests prévus, budget de performance absolu | Plan tamponné par le propriétaire |
| T3 Rouge | Écrire et exécuter les tests, dont la parité attendue ; commit local limité à la tranche | Échec pour la raison attendue, pas une erreur du harnais |
| T4 Implémentation | La plus petite modification complète ; helpers réutilisés ; raccourcis commentés `shortcut:` + lot nommé | Diff |
| T5 Vert | Format, lint strict, tests ciblés sur services réels, audit des dépendances, scénarios de la tranche | Exit 0 partout |
| T6 Performance | Mesurer l'implémentation de la branche (build de production, données réalistes) ; optimiser seulement un goulot démontré, puis remesurer | Mesures avec SHA ; gain avant/après ou absence d'optimisation justifiée |
| T7 Parité | Comparer sorties, messages, statuts et journaux à la référence mot pour mot, hors valeurs variables | Aucun écart non accepté |
| T8 Revue | `/ponytail:ponytail-review` s'il est installé ; puis, sur le diff simplifié, sous-agent neuf en lecture seule et gardien des invariants (auth, secrets, journal, données, concurrence) | Rapports consignés ; zéro must-fix |
| T9 Suite | Suite complète, une fois par version du code ; re-sommer passés/échecs/ignorés | Exit 0 ; compteurs ; `git write-tree` (tout indexé) |
| T10 Documentation | Écarts, registre, fichier d'état (point de reprise), `README` si faux | Chiffres réels de T6 et T9 |
| T11 Publication | `git status` propre ; commit vert ; validation explicite avant push ; suivre la CI jusqu'au bout | Seule la doc diffère de l'arbre testé ; CI verte sur le SHA poussé |

## Retours

- Code ou test modifié après T5 : retour à T5.
- Périmètre, contrat ou budget modifié : retour à T2.
- CI rouge : reproduire en local, retour à T4.
- La référence a avancé : revérifier les surfaces touchées avant de publier.

## Étapes sans objet

Une étape sans objet (performance d'une correction de texte, parité d'une surface nouvelle, absence de CI) n'est pas sautée en silence : la noter « sans objet » avec la raison.
