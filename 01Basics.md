JavaScript is an object-oriented, first-class function script language. This chapter introduces basic concepts including:       

1.1 [Data formats](https://github.com/jchristlieb/intro-javascript/wiki/1.-Fundamentals#11-data-formats)       
1.2 [Variables](https://github.com/jchristlieb/intro-javascript/wiki/1.-Fundamentals#12-variables)      
1.3 [Instances](https://github.com/jchristlieb/intro-javascript/wiki/1.-Fundamentals#13-instances)        
1.4 [Mathematical operations](https://github.com/jchristlieb/intro-javascript/wiki/1.-Fundamentals#14-mathematical-operations)       
1.5 [Mathematical assignment operators](https://github.com/jchristlieb/intro-javascript/wiki/1.-Fundamentals#15-mathematical-assignment-operators)       
1.6 [Build-in methods and libraries](https://github.com/jchristlieb/intro-javascript/wiki/1.-Fundamentals#16-build-in-methods-and-libraries)       
1.7 [String interpolations](https://github.com/jchristlieb/intro-javascript/wiki/1.-Fundamentals#17-string-interpolations)



## 1.1 Data formats    
* **string:** letters, numbers, an special characters. A string cab be any text that starts and ends with either double quotes (") or single quotes (').     
`'I am a string'` `'I am 5 years old!'` `"5.42"`
* **numbers:** data that consist of integers and decimal numbers.      
`5` `0.33334` `-4` `0`            
* **booleans:** data that has either the value true or false. Must be written in lower case words.   
`true` `false`     
* **null:** data that represents an empty value. Must be written in lower case words.    
`null` 
* **undefined:** a variable that has not defined any value.    
`undefined`


## 1.2 Variables
Variables allow us to assign data to a word and use the word to reference the data. 

* **constant variables:** use the keyword `const` and can **not** be assigned to a new value
* **let variables:** use the keyword `let` and may be assigned to new values  

Note, the second example will print a **syntax error**:

```javascript
let numberOne = 'Borussia Dortmund';
numberOne     = 'Bayern Munich';
console.log(numberOne); // Bayern Munich 

const numberTwo = 'Borussia Dortmund';
numberTwo       = 'Bayern Munich';
console.log(numberTwo); // Syntax error
```
## 1.3 Instances
* **instance:** when you add a new piece of data to an JavaScript program it'll be stored as **an instance of the data forma**.     
`var bvb = 'BVB is a great football club';` -> `BVB is a great football club` is saved as an instance of a string    
`var title = 5;` -> `5` is saved as an instance of a number


## 1.4 Mathematical operations 
Math operations can be conducted on the data type numbers. 

* **addition:** add numbers with `+`     
`console.log(5+5);` // 10
* **subtraction:** subtract numbers with `-`      
`console.log(9-4);` // 5
* **division:** divide numbers with `/`      
`console.log(6/3);` // 2
* **multiplication:** multiply numbers with `*`      
 `console.log(2*2);` // 4

## 1.5 Mathematical assignment operators 
On a given equation, an assignment operator assign to the left operand a value equal to the right operand. Consider the following example:

```javascript
let x = 5;
    x = x + 3;
```
It is confusing and redundant to write `x` twice in this case. JavaScript has a solution called mathematical assignment operators.  

```javascript    
// given that x = 5 
x += 2; // 7
x -= 4; // 1
x /= 2; // 2.5
x *= 3; // 15
```
A [complete list of assignment operators](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Operators/Zuweisungsoperator) in JS is available at MDN.



## 1.6 Build-in objects and libraries 
JavaScript (and all programming languages) have intrinsic, so-called build in objects that create the essential functionality of the language. In contrast, there are a great number of external libraries, frameworks, and plugins that build functionality on top of the core JavaScript language. 
  * [list of build-in objects at MDN sorted by category](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects)
  * [database of external libraries at javascripting.com](https://javascripting.com)   

### 1.6.1 Text processing (string)
There are properties and methods that help you make operations on strings.     
* **property:** every instance of a string has a property called **.length**. It stores the number of characters of an instance. 
   
     ```javascript
     let bvb = 'bvb is a great football team';  
     console.log(bvb.lenght)` // 28 (characters + white spaces)
     ```
* **methods:** a string instance has methods that calculate new information as needed. JavaScript has several frequently used text processing operations saved as build-in methods. Build-in methods can only be called in combination with an instance. 
  * **syntax:** string.methodName() -> notice that parentheses `()` always follow the method name
  * [list of available build-in methods for strings at MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) 
  * as an example **.toUpperCase()** is a method that transforms a string to upper case characters

     ```javascript
     let bvb = 'BvB is a great football team';
     bvb     = bvb.toUpperCase();
     console.log(bvb); // BVB IS A GREAT FOOTBALL TEAM
     ```     

### 1.6.2 Mathematical calculations 
Math operations can be processed with the build-in object called `Math` that consists of properties and methods. Further you do not need an instance to call a math operation. 

* **syntax:** call a property or method simply with `Math.propertyName` or `Math.methodName()`
* [MDN lists available math operations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math )
* As an example, if you want to have a random integer between 1 and 100 you simply combine the methods `Math.floor()` (-> returns the largest integer to a given number, e.g. 3.4 // 3) and `Math.random()` (-> returns a random number between 0 and 1).     

     ```javascript
     let randomNumber = Math.floor(Math.random() * 100);
     console.log(randomNumber); // prints any whole number between 0 and 100
     ```
    
## 1.7 String interpolations 
With an interpolation you can insert the value saved in an variable into a string. This this possible with two different syntax. 

* JS ES 5 and older interpolation:     

   ```javascript
   let bestFootballTeam = 'BVB';
   let title            = 5;
   console.log('The best football team in Germany is' + bestFootballTeam '. They won ' + title ' title.')
   ``` 

* JS ES 6 interpolation:     

   ```javascript
   let bestFootballTeam = 'BVB';
   let title            = 5;
   console.log(`The best football team in Germany is ${bestFootballTeam}. They won ${title} title.`)
   ``` 


