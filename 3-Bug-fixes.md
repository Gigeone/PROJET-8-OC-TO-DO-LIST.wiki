## 1. unable to add a new todo

This was caused due to type issue in addToDo function.

`Controller.prototype.adddItem = function (title) {` is changed as below.

`Controller.prototype.addItem = function (title) {`

## 2. change the method of generating new id

The initial mechanism of generating a new id can lead to creating duplicate ids.

    var newId = "";
    var charset = "0123456789";
    for (var i = 0; i < 6; i++) {
    newId += charset.charAt(Math.floor(Math.random() * charset.length));
    }

above id generation mechanism changed as below. `var newId = new Date().getTime();`