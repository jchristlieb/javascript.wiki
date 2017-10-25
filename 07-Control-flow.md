Control flow statements enable JavaScript programs to make decisions by executing code based on a condition. If a given condition is true we execute one block of code. If this statement is false, we execute another block of code. Control flows can be realized with **if/else statements**, **while statements** or **switch statements**.  

Here is an example with a **while loop** that tests if `number` evaluates to `true`:   

```javascript 
let number = true;
while (number !== false) {  
  console.log(`BVB won the last game`);
  number = Math.random() > 0.2;
} 

console.log('Oh no, now BVB lost a game')

// output (always different but something like that)
BVB won the last game
BVB won the last game
BVB won the last game
BVB won the last game
Oh no, now BVB lost a game
```

Another example with an **switch statement**:    

```javascript 
const hobby = ['go running', 'play basketball'];
let activity = hobby[Math.floor(Math.random() * 3)];
switch (activity) {
  case hobby[0] :
    console.log(`Today I go running`);
  break;
  case hobby[1] :
    console.log(`Today I play basketball`);
  break;
  default : 
   console.log(`Lets see what the day has to offer`);
  break;
}
```

## 7.1 True and false values 
Not only booleans can be tested for true and false. Indeed, all other data types have truthy and falsy values. In case a variable is set it corresponds to true. Unless, it contains one of the following values:

* `false`
* `0` or `-0`
* `''` (empty strings)
* `null`
* `undefined`
* `NaN` (not a number)
* `document.all`

## 7.2 Comparison operators
Comparison or logical operators are used in statements to determine equality or difference between variables or values. 

* `==`  -> equal to 
* `===` -> equal value and type 
* `!=`  -> not equal
* `!==` -> not equal value nor equal type 
* `>`   -> greater than
* `<`   -> less than
* `>=`  -> greater than or equal 
* `<=`  -> less than or equal
* `&&`  -> both must be true 
* `||`  -> either can be true 

## 7.3 Short way to test true || false 

* test for truth: `if(variable){ // code block} else { // code block};`
* test for false: `if(!variable){ // code block} else { // code block};`

Here is an example:     
```javascript
const isRaining = false; 

if(isRaining) {
  console.log(`Dont forget to take an umbrella`);
} else {
  console.log(`Enjoy the sun`);
}

// output: 
Enjoy the sun
```