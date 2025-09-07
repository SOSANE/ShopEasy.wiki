Pour la création et documentation du travail, on peut séparer le travail au plus bas niveaux à l'aide de ticket.

Si on prend le projet `ShopEasy`. Chaque ticket peut commencer avec `SE-XX` où `XX` est  le numéro de ticket.

Avant le premier sprint, il sera nécessaire de fork le `SosanesTemplateProject` avec un tout nouveau nom `ShopEasy`. Il faudra aussi créer une branche `develop` à partir de `main`. Protéger `main` contre tout push. Créer un nouveau `projet` et aussi un `Wiki` (sur le répertoire GitHub). Dans la section projet, on peut avoir un projet style kanban et un backlog. C'est là qu'il faudrait écrire nos sprints et nos tickets, comme décrit ci-dessous.

### Standard et travail en équipe
On essaie de former des standards de développement en équipe. Le template `SosanesTemplateProject` a déjà un `workflow` basique qui va build, tester les API backend et vérifier la qualité du code sur chaque `push` ou `pull_request` sur les branches `main` et `develop`. Ce sont les étapes (steps) `build`, `test` et `quality_gate`: `quality_gate` est toujours exécuté pour rouler `Black formatter` (vérification du formatage python), `Pylint` (linter pour Python) et `ESLint` (linter pour javascript). `test` est exécuter seulement si `build` exécute correctement.

Concernant l'étape `quality_gate`, lors de `pull_request`, on peut recevoir en commentaires les retours de `Black formatter`, `Pylint` et `ESLint` via l'action `ReviewDog`. Ce qui facilite grandement la phase de review.

Lorsqu'on commence à travailler sur un nouveau ticket, il faut créer une branche (à partir de la branche `develop`) qui as le numéro et le nom du ticket qui va être fait. Par exemple, une personne est attribué au ticket **SE-01 - Initialisation du projet**, elle doit créer une branche du nom `SE-01-Initialisation-du-projet`. Dans le kanban du projet, on change le statut du ticket à `In progress` et se l'assigner.

Chaque message sur les commits doit commencer avec le numéro du ticket suivie de la description du commit. Par exemple, on ajoute une nouvelle page et on commit ce changement avec le message `[SE-XX] Création d'une nouvelle page SearchPage.jsx`.

Il est interdit de push directement sur les branches `develop` et `main`. Lorsqu'on termine ticket, il est important de créer une toute nouvelle pull request pour merge vers la branche `develop` (et que cette branche soit aussi mis-à-jour s'il y a eu de nouveaux changements sur la branche `develop`). Il faut s'assurer d'écrire une bonne description à ce pull request à l'aide du `.github/pull_request_template.md` qui est automatiquement ajouter comme description. Il s'ajouter soi-même comme `assignees` et choisir un autre membre de l'équipe comme `reviewers`. Sur le kanban, on peut changer le statut du ticket en `In review`.

À la suite des retours de `ReviewDog`, on peut recevoir des commentaires de `github-actions[bot]`.

Le ou les `reviewers` peuvent laisser des commentaires pour s'assurer de la qualité du code et de la logique qui va être implémentée. Cette ou ces personnes peuvent laisser des commentaires. L'`assignee` se doit de répondre aux commentaires en ajoutant de nouveaux changements puis en `resolve conversation`. Le cycle de `review` continue ainsi. 

Quand le `reviewer` est satisfait de la qualité du code, cette personne peut l'approuver. C'est qu'après l'approbation du `reviewer` que l'on peut merge la branche sur `develop`. Après le merge, on peut changer le statut du ticket à `Done`.

Lorsque plusieurs tickets ont été merge sur `develop`, on peut créer une nouvelle branche à partir de celle-ci et l'appeller dans le format `Release-X.X.X`. Ensuite, il protéger cette nouvelle branche pour interdire les merge et les push sur celle-ci. Ensuite, on peut faire une nouvelle pull request sur `main` pour sortir une nouvelle `release`.

## Sprints
- [Sprint 1](#)
- [Sprint 2](#)