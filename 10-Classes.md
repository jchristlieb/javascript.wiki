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

## 10.3 Methods
Class methods and getter/setter syntax is the same as it is for objects. With one exception: **you can not include commas between methods!** 

In the following example we add getter methods for name and goals scored:    

```javascript
class Player {
  constructor(name, club, goals) {
    this._name = name;
    this._club = club;
    this._goals = goals;
  }
    
    get name() {
      return this._name;
    }
    
    get goals() {
      return this._goals;
    }
    
    addGoals(newGoal) {
      this._goals += newGoal;
    }
    
}

const Messi = new Player('Messi', 'FC Barcelona', 5);
console.log(Messi);

Messi.addGoals(2);
console.log(Messi);
console.log(Messi.goals);


//output: 
Player { _name: 'Messi', _club: 'FC Barcelona', _goals: 5 }
Player { _name: 'Messi', _club: 'FC Barcelona', _goals: 7 }
7
```    

* note that the properties are prepended by an `_`
* `addGoals(newGoals)` is a method that accepts the argument `newGoals` and adds the value to the value of `this._goals`
* note that the syntax for calling methods and properties didn't change compared to calls on objects
   * **method call:** instanceName.metodName(); -> `Messi.addGoals(2);`
   * **property call:** instanceName.propertyName; -> `console.log(Messi.goals);`

### 10.3.1 Static Methods
Static method** is a way to apply a specific method to a specific class only. This means the static method can not be called by any instance of this class. 

* a **static method** must be initiated with the keyword `static`
* it can be called with `className.methodName()` but **not** with `childName.methodName()`

**Attention**: unable to provide a working example ...


## 10.4 Inheritance
Inheritance can be used when multiple classes share the same properties or methods. With inheritance we decrease the amount of code that need to be written. 

```javascript
class Striker extends Player {
  constructor(name, position) {
    super (name);
    this._position = position;
  }
}

const Werner = new Striker ('Timo Werner', 'Striker');
console.log(Werner);

// output: 
Striker {
  _name: 'Timo Werner',
  _club: undefined,
  _goals: undefined,
  _position: 'Striker' }
```    

* expand a parent class to child class with the keywords `extends` and `super`
   * `extends` makes the properties and methods of the parent class available to the child class
   * `super()` calls the constructor of the parent class and hands the arguments of the child class over to the parent constructor and runs it for the particular child class
* a new instance is called with the keyword `new`
   * `const Werner = new Striker ('Timo Werner', 'Striker');`


