# Graphe conception de la Base de donnée
![image](uploads/3885b7db532e3a3bdeedfe83d8ec4d5a/image.png)

![image](uploads/84785fbbbf084e5c53a890d1743e8476/image.png)

# Routes
```
  '' => 'QuestionController',
  'index' => 'QuestionController',
  'login' => 'LoginController',
  'login_logout' => 'LoginController@loginLogout',
  'new_account' => 'LoginController@newAccount',
  'add_account' => 'LoginController@addAccount',
  'loginSubmit' => 'LoginController@parseInput',
  'mainscreen' => 'QuestionController',
  'add_question' => 'QuestionController@showAddView',
  'add_answer' => 'QuestionController@addAnswer',
  'add_comment' => 'QuestionController@addComment',
  'add_comment_answer' => 'AnswerController@addCommentAnswer',
  'parse_add_form' => 'QuestionController@parseInput',
  'user_questions' => 'QuestionController@userPosts',
  'editQuestion' => 'QuestionController@edit',
  'editAnswer' => 'AnswerController@edit',
  'editComment' => 'CommentController@edit',
  'parse_edit_form' => 'QuestionController@parseEditForm',
  'parse_edit_comment_form' => 'CommentController@parseEditForm',
  'parse_edit_answer_form' => 'AnswerController@parseEditForm',
  'delete' => 'QuestionController@delete',
  'logout' => 'LoginController@logout',
  'question' => 'QuestionController@showQuestion'
```

# Tests
![image](uploads/3cd58c23c4fa28a7740d9d436b95b417/image.png)

Voir les tests sous [le lien](https://gitlab-etu.ing.he-arc.ch/titusvit.abele/stonksoverflow/-/tree/main/mini-framework/app/tests)

# Affichage mobile
L'affichage mobile s'active lorsqu'on passe en dessous de 640 pixels de largeur.

# Schéma d'interaction
![image](uploads/7c3bbd54127bb7b6a198d5a905f2119e/image.png)

# Documentation du modèle
[DocModels.zip](uploads/5729acaf8dd9ef779b473e8140274db3/DocModels.zip)