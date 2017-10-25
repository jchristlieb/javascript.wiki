Scope refers to where a variable can be accessed in a program. Variables can be accessed from everywhere within a program (global scope) or from a specific context (block scope) only. This depends entirely form where the variable is declared. **It is of utter importance to understand the idea of scope in JavaScript!** 

* 8.1 Global scope
* 8.2 Block scope
* 8.3 Keyword `this`

## 8.1 Global scope

* variables with global scope are declared **outside of curly braces `{}`**
* global variables make data accessible from any place within a program 
* **Attention:** global scope variable should be used with caution as they may collide with more local scope variables and thus cause unexpected behavior
* global scope variables pollute the global namespace

## 8.2 Block scope 

* a block refers to the `{}` braces of a **function**, a **loop**, or an **if/else statement** and serves as an important structural marker for our code
* block scope means, that a variable defined inside a block is **only available within the `{}` braces of the block**
* block scope is a powerful tool in JavaScript, since it allows us to define variables with precision and do not pollute the global namespace

## 8.3 Keyword `this`

coming soon 