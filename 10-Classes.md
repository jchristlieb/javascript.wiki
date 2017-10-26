In JavaScript classes can be used to quickly produce similar objects. Think of it like a template for objects. Thus, classes are a great way to reduce code and debugging time. 

10.1 Constructor
10.2 Instance     
10.3 Methods     
10.4 Inheritance      

## 10.1 Constructor 
The **constructor** is a method that is used to initiate an object with the keyword `class`. JavaScript calls the `constructor()` method every time it creates a **new instance of a class**.

Here is an example of a class called Player:     

```javascript
class Player {
  constructor(name, club) {
    this.name = name;
    this.club = club;
  }
}
``` 

* **Player** is the name of the class. Its best practice to **capitalize and CamelCase** class names
* the constructor of the Player class accepts to arguments `name` and `club`
* inside the constructor we use the `this` keyword. It refers to an instance of that class

## 10.2 Instance 
An instance is an object that contains the property names and methods of a class. 

* with the `new` keyword you can create a new instance of a given class    

```javascript 
const playerMessi = new Player('Messi', 'FC Barcelona');
console.log(Messi);

// output: 
Player { name: 'Messi', club: 'FC Barcelona' }
```  