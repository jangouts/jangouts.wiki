This page aims to be a documentation or reference document, derived of the migration of Jangouts to Angular 2. It will contain the reasons for why a technology or tool is chosen instead of another, and it will have the changes that the migration could produce in a functionality or the user interface.

## Introduction
During the migration of Jangouts to Angular 2 some technologies and tools was changed.

* All JavaScript code was replaced by TypeScript.
* Gulp was droped in favour of Webpack.

## Why TypeScript?
TypeScript compiles to clean, simple JavaScript code which runs on any JavaScript engine that supports ECMAScript 3 (or newer).

There are four key points to choose TypeScript:
* **Superset of JavaScript.** This means that a lot of code can be reused during
the migration to Angular 2 without have to rewrite it.
* **Optional type system.** Types make the code less error prone and enable to use
highly-productive development tools and practices like static checking and code
refactoring.
* **Features from the future.** The use of TypeScript allows to use a bunch of
features from ES6 and beyond in current (ES3 and ES5 level) JavaScript engines.
* **Angular 2 is build with TypeScript.** This not implies the use of TypeScript to
make an Angular 2 application, but using it we obtain a better integration and
productivity improvements while coding.

## Why Webpack?
Webpack is a module loader and bundler akin to solutions like Browserify. All Webpack cares about is working with files and bundles, it does not care if you use Npm, Bower, etc.

Webpack brings some interesting features to the development process and for make the production build:
* **Hot Module Replacement.** This feature refresh the code while coding, like LiveReload and similar tools, but it allows the application to maintain its state.
* **Bundle Splitting.** Webpack allows to bundle all the code together or splited in different files and can even load them dynamically as the application gets executed.
* **Asset Hashing.** Webpack, can easily inject a hash to each bundle name (e.g., app.d587bbd6e38337f5accd.js). This allows to invalidate bundles on the client side as changes are made. 