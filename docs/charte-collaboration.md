# Charte de collaboration

Cette charte définit les règles de travail communes pour tout projet versionné avec Git. Elle vise à garder un historique lisible, des revues efficaces et une livraison fiable.

---

## 1. Convention de nommage des branches

### Branches permanentes

| Branche | Rôle |
|---|---|
| `main` | Code stable, déployable. Protégée : aucun push direct. |
| `develop` | Intégration continue des fonctionnalités (si le projet utilise ce flux). |

### Branches de travail

Format : `<type>/<ticket>-<description-courte>`

| Type | Usage | Exemple |
|---|---|---|
| `feature` | Nouvelle fonctionnalité | `feature/123-export-csv` |
| `fix` | Correction de bug | `fix/245-erreur-calcul-taux` |
| `hotfix` | Correctif urgent en production | `hotfix/301-fuite-memoire` |
| `refactor` | Refactorisation sans changement fonctionnel | `refactor/150-simplifier-pipeline` |
| `docs` | Documentation uniquement | `docs/88-guide-installation` |
| `chore` | Maintenance, dépendances, CI | `chore/77-maj-dependances` |
| `test` | Ajout ou amélioration de tests | `test/190-tests-ingestion` |

### Règles

- Minuscules uniquement, mots séparés par des tirets (`-`), sans accents ni espaces.
- Description courte et explicite (3 à 5 mots maximum).
- Toujours inclure le numéro de ticket quand il existe.
- Une branche = un sujet. Éviter les branches « fourre-tout ».
- Durée de vie courte : viser moins de 5 jours ouvrés avant la fusion.
- Supprimer la branche (locale et distante) après la fusion.

---

## 2. Règles de commits

### Format (Conventional Commits)

```
<type>(<portée optionnelle>): <résumé à l'impératif>

<corps optionnel : pourquoi et comment>

<pied optionnel : références, breaking changes>
```

Exemple :

```
feat(ingestion): ajouter la validation du schéma des fichiers CSV

Les fichiers mal formés bloquaient le pipeline sans message clair.
La validation rejette désormais le fichier avec un rapport d'erreurs.

Refs #123
```

### Types autorisés

`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

### Règles

- Résumé : 72 caractères maximum, à l'impératif présent, sans point final.
- Un commit = un changement logique et cohérent (commits atomiques).
- Le projet compile et les tests passent à chaque commit, autant que possible.
- Le corps explique le **pourquoi**, pas seulement le **quoi**.
- Référencer le ticket dans le pied (`Refs #123`, `Closes #123`).
- Signaler les ruptures de compatibilité avec `BREAKING CHANGE:` dans le pied.
- Ne jamais committer de secrets (mots de passe, clés API, jetons) ni de données sensibles ou personnelles.
- Ne pas committer de fichiers générés ou volumineux : utiliser `.gitignore`.
- Interdit de réécrire l'historique (`push --force`) sur `main`, `develop` ou toute branche partagée. Sur sa branche personnelle, préférer `--force-with-lease`.

### Pull Requests

- Titre au même format que les commits.
- Description : contexte, changements principaux, comment tester, captures ou résultats si pertinent.
- Taille raisonnable : idéalement moins de 400 lignes modifiées. Découper au-delà.
- Mode de fusion par défaut : *squash and merge* pour garder un historique linéaire (sauf décision contraire du projet).

---

## 3. Critères de revue de code

### Processus

- Toute modification vers `main` / `develop` passe par une Pull Request.
- Au minimum **1 approbation** (2 pour les changements critiques : sécurité, données, infrastructure).
- L'auteur ne fusionne pas sa propre PR sans approbation.
- Délai de première réponse du relecteur : **24 h ouvrées maximum**.
- La CI doit être au vert avant la fusion.

### Checklist du relecteur

**Fonctionnel**
- [ ] Le code répond au besoin décrit dans le ticket.
- [ ] Les cas limites et les erreurs sont gérés.

**Qualité du code**
- [ ] Lisible, nommage clair, pas de duplication évitable.
- [ ] Respecte les conventions et le style du projet (linter / formateur).
- [ ] Pas de code mort, de `TODO` orphelin ni de débogage oublié.

**Tests**
- [ ] Tests ajoutés ou mis à jour pour le nouveau comportement.
- [ ] Les tests existants passent.

**Sécurité et données**
- [ ] Aucun secret ni donnée sensible dans le code ou les logs.
- [ ] Les entrées sont validées ; les accès aux données respectent les droits.

**Performance et maintenabilité**
- [ ] Pas de régression de performance évidente.
- [ ] Les choix techniques non triviaux sont commentés ou documentés.

**Documentation**
- [ ] README, docs ou changelog mis à jour si nécessaire.

### Bonnes pratiques de relecture

- Commenter le code, jamais la personne. Formuler en suggestions ou en questions.
- Distinguer clairement les remarques **bloquantes** des **suggestions** (préfixe `nit:` pour les détails mineurs).
- L'auteur répond à chaque commentaire (corrigé, discuté ou refusé avec justification).
- En cas de désaccord persistant après deux échanges, passer à un échange oral ou solliciter un tiers.

---

## 4. Traitement des conflits

### Conflits Git

**Prévention**
- Synchroniser souvent sa branche avec la branche de base (`git fetch` puis `rebase` ou `merge`, au moins une fois par jour).
- Garder des branches courtes et des PR petites.
- Prévenir l'équipe avant de modifier massivement un fichier partagé (renommage, reformatage global).

**Résolution**
1. Mettre à jour sa branche : `git fetch origin && git rebase origin/main` (ou `merge` selon la convention du projet).
2. Résoudre les conflits fichier par fichier en comprenant l'intention des deux côtés ; en cas de doute, contacter l'autre auteur.
3. Relancer les tests et la CI après la résolution.
4. Ne jamais résoudre un conflit en écrasant aveuglément (`--ours` / `--theirs`) sans vérification.
5. Documenter dans la PR toute résolution non triviale.

### Conflits techniques ou de priorités

1. Discussion directe entre les personnes concernées (objectif : décision sous 48 h).
2. Si aucun accord : recours au référent technique ou au responsable de projet.
3. La décision est tracée (ticket, ADR ou compte rendu) et appliquée par tous.
4. Principe : « disagree and commit » : une fois la décision prise, on avance ensemble.

### Conflits relationnels

- Privilégier le dialogue respectueux et factuel, en privé d'abord.
- Escalade au responsable si la situation ne se résout pas.

---

## 5. Definition of Done (DoD)

Une tâche est **terminée** uniquement si tous les critères suivants sont remplis :

**Code**
- [ ] Le code est fusionné dans la branche cible via une PR approuvée.
- [ ] Il respecte les conventions de nommage, de commits et de style.
- [ ] Le linter et les contrôles de qualité passent sans erreur.

**Tests**
- [ ] Tests unitaires et/ou d'intégration écrits et au vert.
- [ ] Les critères d'acceptation du ticket sont vérifiés.
- [ ] Aucune régression constatée.

**Revue et validation**
- [ ] Revue de code effectuée, remarques bloquantes traitées.
- [ ] La CI/CD est entièrement au vert.
- [ ] Validation fonctionnelle par le demandeur ou le product owner si applicable.

**Documentation**
- [ ] README, documentation technique ou utilisateur mis à jour.
- [ ] Changelog renseigné pour les changements visibles.

**Sécurité et données**
- [ ] Aucun secret ni donnée sensible exposé.
- [ ] Les impacts sur les données (schéma, migration, qualité) sont documentés.

**Livraison**
- [ ] Déployé (ou prêt à déployer) dans l'environnement cible.
- [ ] Le ticket est mis à jour et fermé, avec lien vers la PR.
- [ ] La branche de travail est supprimée.

---

## 6. Révision de la charte

Cette charte est un document vivant. Toute personne de l'équipe peut proposer une modification via une Pull Request. Elle est revue au minimum une fois par trimestre ou après un incident révélateur.

| Version | Date | Modification |
|---|---|---|
| 1.0 | 2026-12-20 | Version initiale |