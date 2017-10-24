One of the greatest abilities of computers is to repeat a task multiple times. Loops let us tell the computer to run a block of code multiple times. This way we do not need to write down a code over and over again. 

* 5.1 [For loops](https://github.com/jchristlieb/javascript/wiki/5.-Loops#51-for-loops)
* 5.2 [Nested for loops](https://github.com/jchristlieb/javascript/wiki/5.-Loops#52-nested-for-loops)
* 5.3 [While loops](https://github.com/jchristlieb/javascript/wiki/5.-Loops#53-while-loops)
* 5.4 [Infinite loops](https://github.com/jchristlieb/javascript/wiki/5.-Loops#54-infinite-loops)

## 5.1 For loops
The for loop runs through a code a number of times. Depending on the condition,loops may iterate forward or backward. The syntax is as follows:    

```javascript
for (iterator variable, stop condition, post iteration) {
// code block
}
```    

* **iterator variable:** sets the start condition for a loop
* **stop condition:** indicates how long the loop should go on
* **post iteration:** tells us what happens after each loop      

```javascript
const bvbPlayer = ['Weigl', 'Bürki', 'Götze', 'Reus'];
const fcbPlayer = ['Levandowski', 'Robben', 'Neuer'];

// forward loop
for (i = 0; i < bvbPlayer.length; i++) {
   console.log(`<li>${bvbPlayer[i]}</li>`);
}

// backward loop
 for (playerIndex = fcbPlayer.length -1; playerIndex >= 0; playerIndex--) {
   console.log(`${fcbPlayer[playerIndex]} plays for FCB and the national team`);
}
``` 

## 5.2 Nested for loops 
You can run a for loop inside another for loop. For example to compare items in two arrays. Every time the outer for loop runs once the inner for loop will run completely.     

```javascript
const bvbPlayer = ['Weigl', 'Bürki', 'Götze', 'Reus', 'Levandowski'];
const fcbPlayer = ['Levandowski', 'Robben', 'Neuer'];

for (bvbIndex = 0; bvbIndex < bvbPlayer.length; bvbIndex++) {
  for (fcbIndex = 0; fcbIndex < fcbPlayer.length; fcbIndex++) {
    if (bvbPlayer[bvbIndex] === fcbPlayer[fcbIndex]){
      console.log(`${bvbPlayer[bvbIndex]} played for BVB and FCB!`);
    }
  }
}

// result: Levandowski played for BVB and FCB!
```   

## 5.3 While loops
The while loop continues to run while its condition holds true. You can use this loop when you do not know how often the code should run. However, make sure you establish a condition that eventually will be met, otherwise you run into an infinite loop problem. The while loop syntax reads as follows:    

```javascript
while (condition) {
// code block 
}
```  
 
```javascript
const gameResult = ['BVB won', 'BVB played a tie', 'BVB lost'];
let lastGame = 'BVB won';

  while (lastGame === 'BVB won' || lastGame === 'BVB played a tie') {
    console.log(`last game result: ${lastGame}`);
    lastGame = gameResult[Math.floor(Math.random() * 3)]; // index will either be 0 or 1 or 2.
  }
  
console.log(`Oh no, finally BVB lost the last game!`)

// result (always different but something like: 
last game result: BVB won
last game result: BVB played a tie
last game result: BVB played a tie
last game result: BVB played a tie
last game result: BVB won
Oh no, finally BVB lost the last game!
```

## 5.4 Infinite loops
Infinite loops must be avoided at all costs. As they do not stop running technically. In reality they run as long as the computer runs out of memory or the script has been terminated. Infinitive loops may occur in the following cases: 
* **for loops:** no or wrong stop condition -> e.g. a wrong post iteration sign
* **while loops:** when you write conditions that can never be true in the context of the program 