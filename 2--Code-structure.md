## Installation

Téléchargez la dernière version du projet ou clonez le sur votre machine avec la commande git clone  .
Une fois les fichiers installés dans un repertoire, allez dans ce repertoire et lancer la commande npm install pour y installer les dépendances.
Lancez le fichier index.html qui se trouve à la racine du projet.

## Introduction

The application is implemented based on MVC architecture. In this way adding new features, decoupling existing features has become easier. The MVC architecture ensures that actions triggered in view invoke methods from the controller. The controller methods do particular changes to the model and change the state of the model. The model is also controlling the storage itself. When this process ends, the controller returns the response back with the changes reflected in the storage captured through the model.

## Model

The model handles the following actions.

* read
* remove
* removeAll
* update
* getCount

The model is responsible for handling the storage and expose the details from storage by triggering manipulations based on given queries or data.

## View

View handles the user actions and displaying contents. View asks for the particular view fragments from template.js and renders the dom elements based on the output of the controller. The view is also capable of firing events based on the trigger from the controller. It maps with basic functionalities of the application.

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

## Storage

The storage is capable of maintaining the todo data in the LocalStorage. It has the following functions to execute particular actions.

* save - save a new todo
* find - return todo for the given id
* findAll - return all todo data
* remove - remove a todo with the given id
* drop - drop the data in the LocalStorage

## Helper

The helper function provides support functions for selecting elements in the DOM, adding and removing event listeners for the given elements, find parent node when the child is given.