# Retour d'expérience

## Difficulté rencontrée

Lors du développement d'un pipeline d'ingestion de données, deux branches longues modifiaient le même module de transformation. À la fusion, les conflits étaient nombreux et une régression silencieuse a faussé le calcul de certains indicateurs. L'anomalie n'a été découverte qu'en recette, deux jours plus tard.

## Méthode de résolution

Nous avons d'abord localisé le commit fautif avec `git bisect`, puis reproduit l'anomalie dans un test automatisé avant toute correction. Les conflits ont ensuite été résolus avec les deux auteurs, fichier par fichier, afin de comprendre l'intention de chaque modification plutôt que d'écraser l'un des deux côtés. Un court point d'équipe a enfin identifié la cause racine : des branches trop longues, synchronisées trop rarement avec `main`.

## Pratique DevOps retenue

Nous avons adopté l'intégration continue, associée à des branches courtes et à des Pull Requests de petite taille. Chaque PR déclenche automatiquement le linter et les tests, et la fusion reste bloquée tant que la CI n'est pas au vert. Chaque bug corrigé s'accompagne désormais d'un test de non-régression.

Résultat : des conflits plus rares, plus petits, et détectés en quelques minutes plutôt qu'en plusieurs jours.
