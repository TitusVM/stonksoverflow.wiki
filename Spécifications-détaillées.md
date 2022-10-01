## Conception: structure générale du logiciel à écrire (pourra évoluer)

* use cases (indiquant les routes qui seront utilisées)
* modèle de classe / objet (modèle flot/traitement)
* modèle d'interaction avec l'utilisateur (suite du modèle graphique, évt. diagramme de navigation)
  * important de faire un schéma côté web (les URLs vues et les actions vues par le client), puis ensuite de faire le schéma des routes -> contrôleurs -> views côté serveur, y.c. les inclusions côté serveur et les redirections pour le client vers les actions.
* modèle stockage de données (de préférence haut-niveau: conceptuel ou entité-association, y.c. les cardinalités qui permettent ensuite de décider comment les relations sont implémentées: foreign keys (références) ou table intermédiaire dans le modèle logique)
* modèle sécurité (quels URLs accessibles sous quelles conditions: peut se faire comme ajoutes sur le use case)

## CRUD pour les questions et réponses

Il s'agit de pouvoir créer, lire, modifier et supprimer des questions dans l'interface graphique de l'application web en appliquant les changements (ou créations/suppressions) directement dans la base de données. 

Le premier pas sera de trouver un moyen adéquat d'enregistrer les questions dans la base, il n'est pas forcément nécessaire de les sécuriser mais il faut absolument penser à bien échapper les caractères spéciaux car le but du forum est aussi de pouvoir poster du code (par exemple SQL) qui doit être ignoré par la base.

## Login optionnel pour utilisateur

Le but de l'application est entre autre de permettre aux utilisateurs de pouvoir consulter des questions et des réponses sans forcément être loggés sur le site. Il s'agit dans cet issue de trouver une solution à cette problématique :
* Un utilisateur doit être capable de pouvoir créer un compte et se logger pour poser des questions ou des réponses
* Un utilisateur non loggé peu entre-autre consulter les questions et réponses mais ne peut pas interagir avec les autres utilisateurs sur l'application web.

## Affichage des questions et réponses

Pour que l'affichage corresponde avec les attentes du client il faut que :
* Les questions soient affichées selon pertinence
* La réponse la plus adéquate est marquée comme réponse par l'utilisateur qui a posé la question originellement
* Les réponses sont affichés sous les questions avec la solution en premier
* Il ne peut pas y avoir plusieurs réponses marquées comme solution

## Implémentation Markdown

Possibilité de rédiger les questions et réponses utilisant le formattage markdown.

# Système de vote sur les questions et réponses

Système de vote pour pouvoir mieux trier les questions et réponses selon pertinance et activité des utilisateurs. Il faudra résoudre plusieurs problématiques :

* Comment synchroniser les compteurs de votes avec la base de données (si deux utilisateurs "upvotent" le même post en même temps)
* Comment afficher le compte et l'option de vote