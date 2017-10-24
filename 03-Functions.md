Functions are like recipes. They accept data, perform action on those data, and return a result. The beauty of functions is that they are reusable. Once written, it can be used over and over again. 

3.1 [Elements of a function](https://github.com/jchristlieb/intro-javascript/wiki/3.-Functions#31-elements-of-a-function)     
3.2 [Declaration of a function](https://github.com/jchristlieb/intro-javascript/wiki/3.-Functions#32-declaration-of-a-function)     
3.3 [Parameter and arguments](https://github.com/jchristlieb/intro-javascript/wiki/3.-Functions#33-parameter-and-arguments)     
3.4 [Return Statement](https://github.com/jchristlieb/intro-javascript/wiki/3.-Functions#34-return-statement)      

## 3.1 Elements of a function
A functions consists of the following elements:
* keyword `function`
* (optional) **name of the function** (you can also declare an anonymous function)
* parentheses `()`
* (optional) **arguments** which are placed within the `()`
* a **code block** within curly brackets `{}` that defines the action of the function

## 3.2 Declaration of a function
There are different ways to declare a function:
* **function declaration:** a function that is bound to a declaration or a name. They require the function keyword, a name, and a function body     
 
  ```javascript
  function welcomeGuest () {
    console.log('Happy to see you on our website.');
  }

  welcomeGuest(); // prints: Happy to see you on our website.
  ```

* **function expression:** a function that is stored in a **variable**. Function expressions are identified by the absence of a function name as they immediately trail the function keyword. Moreover, they always end with a semi-colon `;` since they are stored in a variable. Note, **order of writing** matters with function expressions. You can not call a function unless the function had been declared

  ```javascript
  const goodbye = function () {
    console.log('Sad to see you go.');
  }

  goodbye(); // prints: Sad to see you go.
  ```

* **arrow function:** a special type of a function expression is the arrow function. It is characterized with a shorter syntax. For single parameter:`let variableName = parameterName => { // code block };`. For multiple parameter: `let variableName = (parameterOne, parameterTwo) => { // code block };`     


  ```javascript
  const favoritePlayer = () => { console.log('Who is your favorite player?') };

  favoritePlayer(); // prints: Who is your favorite player?
  ```

## 3.3 Parameters and arguments 
A function may also accept data. Indeed this is what functions make flexible and powerful. It is like adding good flavors to your dinner. 

* **parameter:** a parameter is a variable that stores data and is added to a function within the parentheses `()`. Functions may accept 0 to n parameters. 
* **arguments:** arguments are provided when a function is called. Parameters receive arguments as their value.

  ```javascript
  let spectators = 55678;
  const informSpectators = function (spectators) {
    console.log(`Today, we welcome ${spectators} spectators. Thanks for showing up.`);
  };

  informSpectators(spectators); // prints: Today, we welcome 55678 spectators. Thanks for showing up.
  ```    

## 3.4 Return statement 
The `return` statement stops the execution of a function and return a value from that function. It is best practice to use the return statement to get the result of a function. The returned value may indeed be used as a parameter for another function. 

   ```javascript
   function averageGoalsPerGame (Game1, Game2, Game3) {
     const average = ( Game1 + Game2 + Game3 ) / 3;
     return average;
   }

   console.log(averageGoalsPerGame(5,5,2)); // prints: 4
   ```
