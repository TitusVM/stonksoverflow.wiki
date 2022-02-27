# StonksOverflow
Le but est de concevoir et développer une application web similaire au forum [StackOverflow](https://stackoverflow.com/). Les fonctionnalités seront la pose de question et l'affichage de réponses sous forme structurée en fonction de la résolution ou non de la question etc... IL est aussi nécessaire de prévoir un système de tri pour les catégories (éventuellement géré avec des tags ou la pré-selection de catégorie).

## Cahier des charges

### Objectif principaux

* CRUD pour les questions
    * Possibilité de créer, lire, modifier et supprimer des questions
    * Possibilité de créer, lire, modifier et supprimer des réponses qui appartiennent aux questions
    * On ne peut pas créer une réponse sans question associée
* Possibilité de se logger en temps qu'utilisateur
    * Un utilisateur peut créer, modifier et supprimer une question
    * Un utilisateur doit être unique et ne peut pas modifier ou supprimer les questions d'autres utilisateurs
* Une question est visible pour n'importe quel utilisateur qu'il soit loggé ou non
    * Si une question a plusieurs réponses, elles sont affichées et la meilleure réponse est marquée comme "Solution" (cette dernière pourrait par exemple être affichée au début de la liste de réponses)

### Objectifs secondaires

* Possibilité de rédiger les questions en format [markdown](https://daringfireball.net/projects/markdown/syntax)
    * Plus facile pour poster des snippets
* Une fonction upvote
    * Possibilité de ":thumbsup:" ou ":thumbsdown:" une question ou une réponse
    * Ceci pourrait affecter l'ordre dans lequel les questions/réponses sont affichées sur le site en général
    * Une réponse avec un certain nombre
* Sous-réponses/commentaires sous les questions/réponses
* Fonctionnalité de tags/catégories à mettre lors de la création de fonction afin de pouvoir trier les thèmes des questions
* Fonction recherche pour retrouver des questions
* Page de Contact qui présente un formulaire mail pour contacter les développeurs

### Objectifs évolutifs

* Système de points pour gratifier les utilisateurs avec beaucoup de questions/réponses/commentaires "likées"
* Gamification du système de points (achievements et statut d'utilisateur en fonction du nombre de points ammassés)