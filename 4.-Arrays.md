A major concept of programming is how to organize and store data. One way is to use lists. Arrays are JavaScript's way of making lists. 

4.1 [Characteristics of arrays](https://github.com/jchristlieb/intro-javascript/wiki/4.-Arrays#41-characteristics-of-arrays)          
4.2 [Build-in properties and methods](https://github.com/jchristlieb/intro-javascript/wiki/4.-Arrays#42-build-in-properties-and-methods)     

## 4.1 Characteristics of arrays 

* arrays are ordered lists of items. Meaning each item has a numbered position.     
* JavaScript starts counting from 0. Thus the first item on a list is on position 0
* arrays can store any type of data (strings, numbers, booleans, ... )
* arrays are surrounded by `[]` and each item of an array is separated by a `,`    

   ```javascript
   let greatPlayer = ['Weigl', 'Dembele', 'Reus'];
   console.log(greatPlayer); // prints: ['Weigl', 'Dembele', 'Reus'];
   ``` 
* elements (or items) of an array can be accessed by their index number    

   ```javascript
   let greatPlayer = ['Weigl', 'Dembele', 'Reus'];
   console.log(greatPlayer[1]); // prints: Dembele
   ``` 

* update or add elements in an array with `arrayName[index] = 'newData'`

   ```javascript
   let greatPlayer = ['Weigl', 'Dembele', 'Reus'];
   console.log(greatPlayer[1]); // prints: Dembele
   
   # update an element   
   greatPlayer[1] = 'Pulisic';
   console.log(greatPlayer[1]); // prints: Pulisic
   
   # add elements
   greatPlayer[44] = 'Schmelzer';
   console.log(greatPlayer); // prints: [ 'Weigl', 'Pulisic', 'Reus', <41 empty items>, 'Schmelzer' ]
   ``` 

## 4.2 Build-in properties and methods 
Build-in properties help us to receive further information about a specific array. Build-in methods help us to manipulate the array. The syntax is as follows:

* property: syntax is `array.property` -> `console.log(greatPlayer.length); // displays the amounts of items in array greatPlayer
* method: syntax is `array.method()` -> `greatPlayer.push('Reuter');` // adds item 'Reuter' as the end of the array greatPlayer 
* other methods that are often used to manipulate arrays are:
  * `.pop()` -> removes the last item of an array     
  * `.join()` -> joins all elements of an array into a string an returns the string    
  * `.slice()` -> returns a copy of an array into a new array. Arguments are _begin_ and _end_    
  * `.splice()` -> changes the content of an array by removing and/or adding new elements    
  * `.shift()` -> removes and returns the first element  
  * `.unshift()` -> adds one or more elements to an array and returns the new length    
  * `.concat()` -> merges two or more arrays into a new array
A complete list of build-in properties and methods including examples is available at [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)