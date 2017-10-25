An object is a collection of properties anproperties are a link between a name and a value. Think of an object as a representation of a 'real thing' within the physical world. A `book` can be an object with a `price: 19` and a `title: 'Riding your bike around the world'` as properties.    

9.1 Introduction to objects      
9.2 Accessing data      
9.3 Methods       
9.4 `this` keyword       
9.5 Getters and setters       

## 9.1 Introduction to objects 
Objects are characterized by:

* data we store in objects are not ordered 
* objects are **mutable**, that means you can change them after they are created 
* objects can store any kind of data like **strings, numbers, booleans, arrays, functions, methods** and even other **objects**

**Tip:** A great introduction to objects in JavaScript can be found on the [MDN](https://developer.mozilla.org/de/docs/Web/JavaScript/Guide/Mit_Objekten_arbeiten). 

An example of a JavaScript object:      

```javascript
const bikeFrame = {
  name: 'LongHaulTrucker',
  manufacturer: 'Surly',
  colors: ['black', 'white', 'yellow'],
  weight: 10
};
```

## 9.2 Accessing data
You can access data from an object with the **dot notation** or **bracket notation** approach. 

* **dot notation:** calling the objectName and the keyName separated by a `.`
   * `bikeFrame.name`
* **bracket notation:** calling the objectName followed by the keyName in `[]`
   * `bikeFrame['name']`
   * the advantage of the bracket notation is that we can also use variables inside the brackets to select the keys of an object. **Attention**, do not use `''` when you call a variable.  
      * `objectName[variable]`
      
```javascript
let color = 'black';

const bikeFrame = {
  black: 1000,
  white: 800
};

console.log(`The bikeframe costs ${bikeFrame[color]} €`);

// output: The bikeframe costs 1000 €
```    

You may also **add** or **edit** properties within objects. This also works with **dot notation** and **bracket notation**. Comparable to accessing data in an object. 

```javascript
const bikeFrame = {
  black: 1000,
  white: 800
};

console.log(bikeFrame);

// adding a property with the key blue and a value of 500
bikeFrame.blue = 500;

// editing the property with the key white to the value 2000 (from 800)
bikeFrame['white'] = 2000;

console.log(bikeFrame);

// output: 
{ black: 1000, white: 800 }
{ black: 1000, white: 2000, blue: 500 }
```

## 9.3 Methods 
When objects have so called key-function pairs, we call the function a method. Since ES6 methods can easily be added to a function. The syntax is: `methodName () { return XYZ }`

```javascript
const player = {
  name: 'Marco Reus',
  position: 'midfield',
  club: 'BVB',
  age: 28,
  nationalPlayer: true,
  
  hello () { return `Hi, I am Marco Reus` },
  
}

console.log(player.hello());

// output:
Hi, I am Marco Reus
```

## 9.4 `this` keyword

`this` is linked to the scope. It refers to the current object. Make sure you understand the concept behind `this` very well, as it empowers your objects in terms of flexibility.  

* `this.keyName` **inside** an object is the same as `objectName.keyName` **outside** an object

Have a look at this example, it enables the power of `this`:    


```javascript
const player = {
  name: 'Marco Reus',
  position: 'midfield',
  club: 'BVB',
  age: 28,
  nationalPlayer: true,
  
  intro () {
      return `Hi my name is ${this.name}. I am ${this.age} play ${this.position} at ${this.club}.`;
    },
    
  sayHello() {
    if(this.nationalPlayer) {
      return 'I am playing for the national team, too';
    } else {
      return 'I am not yet invited to represent my country on the pitch.';
    }
  }
}

console.log(player.intro());
console.log(player.sayHello());
```   

## 9.5 Getters and setters
Getter and setter allow us to process data before accessing or setting property values. Advantages of using getter and setter are:

* check if new data is valid before setting a property
   * e.g. data must be a number, string, etc 
* perform action on the data while getting or setting a property 
* control which properties can be set an retrieved 
   * e.g. the latest value of an array variable

### 9.5.1 Assigning a property to a setter method

Here is an example for a setter that validates the input of `_age` before setting it: 
* the `_` indicates that a variable may not be accessed directly 
* `set age()` is the setter method, which accepts `ageIn` as the variable
* `this._age = ageIn` ensures that the value of `ageIn` will become the new `_age` (if it is a number)    

```javascript
let person = {
  firstname: 'Jan',
  lastname: 'Christlieb',
  _age: 32,
  
  set age(ageIn){
    if(typeof ageIn === 'number') {
      this._age =ageIn;
    } else {
      console.log('Invalid input: Age must be a number');
      return 'Invalid input';
    }
  }
};

console.log(person._age);
person.age = 'zwanzig';
person.age = 20;
console.log(person['_age']);

//output:
32
Invalid input: Age must be a number
20
```   
### 9.5.2 Accessing a property with a getter method

```javascript
let person = {
  _firstname: 'Jan',
  _lastname: 'Christlieb',
  _age: 32,
  
  set age(ageIn){
    if(typeof ageIn === 'number') {
      this._age =ageIn;
    } else {
      console.log('Invalid input: Age must be a number');
      return 'Invalid input';
    }
  },
  
  get age() {
    console.log(`${this._firstname} ${this._lastname} ist ${this._age} jung.`);
    return this._age;
  },
  
};

console.log(person.age);

//output:
Jan Christlieb ist 32 jung.
32
```