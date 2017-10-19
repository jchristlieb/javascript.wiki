JavaScript syntax is under continuous development to improve the language and fix bugs. However, browser support for updated syntax is not always up to date. As a solution for this gap use a compiler like [Babel](https://babeljs.io/). 

* **compiling:** is the process of of converting one programming language to another. Babel compiles ES6 to ES5.
* **caniuse.com:** the website [caniuse.com](http://caniuse.com/) checks for you the degree of browser support for a certain syntax. 

You can initiate a project with Babel as follows:
1. navigate to your project root and call `npm init` to set up a package.jason file
2. load all Babel packages with `npm install babel-cli -D`
3. edit the package.json file e.g. with `nano package.jason` and add under scripts the following data: `"build" : "babel src -d lib"`
4. load the Babel plugin that compliles ES6 to ES5 with `npm install babel-preset-env -D`
5. create in your project root a with `touch .babelrc` a babel config file
6. edit the .babelrc file with `nano .babelrc` and add the following data:`{ "presets" : ["env"] }`
7. Babel is now set up. Run the compiler with `npm run build`
8. If you want to run the script call `node /lib/filename.js`

More information about the installation and usage can be found on [Babel docs](https://babeljs.io/docs/setup/#installation)



