## Installation

Téléchargez la dernière version du projet ou clonez le sur votre machine avec la commande git clone https://github.com/Gigeone/PROJET-8-OC-TO-DO-LIST.git.  
Une fois les fichiers installés dans un repertoire, allez dans ce repertoire et lancer la commande `npm install` pour y installer les dépendances.  
Lancez le fichier `index.html` qui se trouve à la racine du projet.

## Introduction

The application is implemented based on MVC architecture. In this way adding new features, decoupling existing features has become easier. The MVC architecture ensures that actions triggered in view invoke methods from the controller. The controller methods do particular changes to the model and change the state of the model. The model is also controlling the storage itself. When this process ends, the controller returns the response back with the changes reflected in the storage captured through the model.

## App

C'est ici que l'application s'initialisera, avec sa base de données, son controller, etc... C'est également dans ce fichier qu'est géré la mise à jour de la view au chargement de la page ou à chaque changement d'url (grâce à la fonction $on qui a été définit dans le fichier helpers.js)

Todo : met en place la todo-list "todos-vaillajs" qui sera stockée dans le LocalStorage du navigateur. Elle crée une instance du model qui permettra d'intéragir avec les données (créer, lire, mettre à jour, efface). Le template html de base d'un todo est définit ici, et la view par défaut est attachée à ce template. (dans ce projet, la viewne contient pas de HTML, tout est dans le template.js) Le controller fait alors le lien entre le model et la view.
setView : gère le chargement de la view en fonction de l'url actuelle. Cette fonction est appelée au chargement de la page, mais également lorsque le hashtag de l'url change.

## Model

The model handles the following actions.

* read
* remove
* removeAll
* update
* getCount

The model is responsible for handling the storage and expose the details from storage by triggering manipulations based on given queries or data.

Ce fichier va initialiser le model et s'occupera de récupérer et de gérer les informations dans la base. Nous allons décrire la fonction Model et ses méthodes. À noter que ces méthodes ne sont appelées que dans le fichier model.js, ainsi que dans le fichier controller.js qui va se charger de faire le lien entre la gestion des données et l'affichage des données.

Model : Créé une nouvelle instance de model.
Model.prototype.create : Créé un nouveau model de todo.
Model.prototype.read : Recupère un ou plusieurs models de stockage existant.
Model.prototype.update : Met à jour un model.
Model.prototype.remove : Supprime un model du stockage.
Model.prototype.removeAll : Supprime tous les models du stockage.
Model.prototype.getCount : Compte le nombre de todos.

## View

View handles the user actions and displaying contents. View asks for the particular view fragments from template.js and renders the dom elements based on the output of the controller. The view is also capable of firing events based on the trigger from the controller. It maps with basic functionalities of the application.

Ce fichier va se concentrer sur l'affichage. Les fonctions vont se charger de prendre les données qu'on lui donne (depuis model.js via controller.js) et de les afficher en se servant du template qu'on aura défini dans template.js.

Bien qu'il n'y ai pas de code HTML (comme dit précédemment, cette partie est dans le fichier template.js), c'est pourtant bien le code HTML de la page qui sera modifiée à travers les fonctions de ce fichier.

Il y a deux methods principales liée à la fonction View : bind et render. Toutes les autres sont utilisées par ces deux methods. Nous allons tout détaillé, dans l'ordre d'écriture du code :

View : Définit le template à utiliser et prépare les éléments à cibler via les class CSS.
View.prototype._removeItem : Supprimer un todo.
View.prototype._clearCompletedButton : Affiche ou cache le bouton "Clear completed".
View.prototype._setFilter : "Active" visuellement le bouton de filtre sélectionné.
View.prototype._elementComplete : Raye ou déraye un todo.
View.prototype._editItem : Gère l'affichage lors de l'édition du titre d'un todo existante.
View.prototype._editItemDone : Remet un affichage normal au todo qui vient d'être modifié.
View.prototype.render : Va, selon les paramètres utilisés, lancé une des fonctions suivantes.
showEntries : affiche les todos.
removeItem : retire un todo.
updateElementCount : met à jour le nombre de todos.
clearCompletedButton : mets à jour le bouton Clear completed.
contentBlockVisibility : affiche ou masque le "footer" de la todo-list.
toggleAll : Check tous les éléments.
setFilter : Gère l'affichage des filtres.
clearNewTodo : Vide le champ texte principal de la todo-list.
elementComplete : Gère l'affichage d'un todo complété.
editItem : Gère l'affichage d'un todo en cours de modification.
editItemDone : Gère l'affichage d'un todo dont la modification vient d'être terminée.
View.prototype._itemId : Récupère l'ID d'un todo.
View.prototype._bindItemEditDone : Gère l'affichage lors de la perte de focus du todo en cours d'édition.
View.prototype._bindItemEditCancel : Gère l'affichage du todo dont la modification est annulée.
View.prototype.bind : Attache un gestionnaire d'évènement, avec des évènements javascript associées qui permettront d'effectuer le rendu.

## Controller

The Controller handles the communication between the model and the view. Initially, the controller binds the following functions into the view.

* newTodo - trigger when adding a new todo
* itemEdit - trigger when todo double-clicked to edit
* itemEditDone - trigger when todo edit is completed
* itemEditCancel - trigger when todo edit is cancelled
* itemRemove - trigger when a todo is removed
* itemToggle - trigger when todo state is toggled
* removeCompleted - trigger when clear completed todos
* toggleAll - trigger when changing the state of all todos

In addition to that, the controller is capable of handling routing of the application. The controller identifies the router changes and trigger filter function with relevant state params in setView function.
C'est dans ce fichier que les données de la base (Model) et l'affichage du site (View) seront mis en relation en fonction des actions de l'utilisateur. Quand une action sera effectuée, le controller fera en sorte que cela affecte à la fois les données et l'affichage.

Controller : Crée le lien entre le model et la view.
Controller.prototype.setView : Initialise la vue.
Controller.prototype.showAll : Affiche tous les todos.
Controller.prototype.showActive : Affiche les todos actifs.
Controller.prototype.showCompleted : Affiche les todos complétés.
Controller.prototype.addItem : Ajoute un todo.
Controller.prototype.editItem : Modifie le titre d'un todo.
Controller.prototype.editItemSave : Enregistrer un todo dont le titre a été modifié.
Controller.prototype.editItemCancel : Annule la modification du titre d'un todo.
Controller.prototype.removeItem : Supprime un todo.
Controller.prototype.removeCompletedItems : Supprime tous les todos complétés.
Controller.prototype.toggleComplete : Coche ou décoche un todo.
Controller.prototype.toggleAll : Coche ou décoche tous les todos.
Controller.prototype._updateCount : Met à jour le nombre de todos.
Controller.prototype._filter : Filtre les todos selon leur statut.
Controller.prototype._updateFilterState : Mets à jour le statut coché selon l'url.
## Storage

The storage is capable of maintaining the todo data in the LocalStorage. It has the following functions to execute particular actions.

* save - save a new todo
* find - return todo for the given id
* findAll - return all todo data
* remove - remove a todo with the given id
* drop - drop the data in the LocalStorage

Ce fichier va créer une nouvel objet qui sera la base de données et qui sera stockée dans le LocalStorage du navigateur. Nous allons décrire la fonction Store et ses méthodes. À noter que ces méthodes ne sont appelées que dans le fichier model.js.

Store : Créé une nouvelle base de données dans le LocalStorage du navigateur, si elle n'existe pas déjà.
Store.prototype.find : Permet de trouver un item dans la base à partir d'une requête.
Store.prototype.findAll : Récupère tous les items de la base.
Store.prototype.save : Enregistre un nouvel item, ou met à jour un item déjà existant.
Store.prototype.remove : Retirer un item de la base.
Store.prototype.drop : Efface toute la base.

## Helper

The helper function provides support functions for selecting elements in the DOM, adding and removing event listeners for the given elements, find parent node when the child is given.
Ce n'est pas le fichier le plus important, mais il est primordiale d'aller le lire avant les autres si on souhaite comprendre pleinement certains bouts de code dans les autres fichiers. Au lieu de charger une dépendance très lourde comme jQuery afin d'effectuer quelques opérations très légères, nous avons créé des helpers.

qs : Nommé ainsi pour querySelector, récupère le premier élément html d'après un sélecteur à l'intérieur d'un autre élement (scope).
qsa : Nommé ainsi pour query SelectorAll, récupères tous les éléments html d'après un sélecteur à l'intérieur d'un autre élement (scope).
$on : Attache un addEventListener à un élément existant.
$delegate : Attache un gestionnaire d'évènements à un élément existant ou qui sera créé par la suite.
$parent : Permet de récupérer le parent d'un élément html.
forEach : Simplifie la gestion d'un forEach sur des éléments HTML.

## template

Contrairement au modèle classique de MVC, le code HTML n'est pas géré dans la view mais dans le fichier template.js. Nous allons décrire la fonction Template et ses méthodes. À noter que ces méthodes ne sont appelées que dans les fichiers template.js et view.js.

Template : Fourni un template par défaut.
Template.prototype.show : Récupère le template par défaut et y injecte les informations du todo.
Template.prototype.itemCounter : Gère l'affichage du nombre de todos.
Template.prototype.clearCompletedButton : Gère l'affichage du bouton "Clear completed".