Iteration is the repetition of a process. When a task occurs frequently, it is often the case that JavaScript provides methods that simplify those tasks. When those methods are run on arrays, they are called iterators. The two most important iterators are **forEach** and **map**. 

* a list of all available iterators can be found in [MDN](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Array)
* all iteration methods can be used with arrow function syntax 

## 6.1 .forEach()
`.forEach` will execute the same code on each element of an array. It is doing that in **ascending order** and ignores deleted but not undefined elements. The syntax is as follows:     

`arrayName.forEach(function(element) { // code block });`    

* `arrayName.forEach` calls the .forEach method on the given array
* `function(element)` creates a function that takes a single parameter. For a matter of fact, the name of the parameter does not matter, as the .forEach method takes every element of the array and passes it to the parameter. However, it is beast practice to use a descriptive parameter name. 
* any changes to the iterated array value will not be updated in the original value 
* the `return` value is `undefined`

```javascript
const cities = ['Berlin', 'Quakenbrück', 'Hamburg'];

cities.forEach(function(city) {
  console.log(`${city} is a city in Germany`);
});

// output: 
Berlin is a city in Germany
Quakenbrück is a city in Germany
Hamburg is a city in Germany
```     

## 6.2 .map()
The map() method applies to each element of the given array the provided operation and saves the results to a news array. The syntax:    

`const newArrayName = arrayName.map(function(element){ // code block});` 

```javascript
const cities = ['Berlin', 'Quakenbrück', 'Hamburg'];
const cityInformation = cities.map(function(city){
  return(`${city} is a city in Germany`);
});

console.log(cityInformation);

// output:
[ 'Berlin is a city in Germany',
  'Quakenbrück is a city in Germany',
  'Hamburg is a city in Germany' ]
```

## 6.3 .filter()
The `.filter()` method creates a news array and saves all the elements from the original array that evaluate to true based on the written condition. The syntax:    

`const newArrayName = arrayName.filter(function(element){ // code block});` 

```javascript
const cities = ['Berlin', 'Quakenbrück', 'Hamburg'];
const citiesWithQ = cities.filter(function(city){
  return city.charAt(0) === 'Q';   
});

console.log(citiesWithQ);

// output:
[ 'Quakenbrück' ]
``` 