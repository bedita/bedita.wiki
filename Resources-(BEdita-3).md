This page refers to **BEdita v3** - see [[Wiki Home|Home]] for **BEdita v4**

***

 * BEdita website: https://www.bedita.com/
 * BEdita3 docs: http://docs3.bedita.net
 * BEdita3 REST API documentation: https://docs.bedita.net/en/stable/
 * BEdita3 PHP apidoc: https://apidoc.bedita.net/3-stable/
 * BEdita support on Google Group: https://groups.google.com/forum/#!forum/bedita (dismissed)

***

Tips to install BEdita3

When you have cloned BEdita from git, you can install BEdita using the install wizard.
In order to use the wizard, you have to follow some simple steps:

1. go to your environment BEDITA root
    * cd /var/www/bedita

2. set write permits for some folders
    * chmod a+w -R bedita-app/tmp/
    * chmod a+w -R bedita-app/webroot/files/
    * chmod a+w -R bedita-app/conf

Now you can use the BEdita install wizard, opening with a browser the url http://localhost/bedita


***
# Migrate a frontend to new structure with paths.php

## Update your repository

- Create a `path.php.sample` in your `/config` folder (you can use this [template](https://github.com/bedita/boilerplate/blob/master/config/paths.php.sample))
- Move your `/webroot/index.php.sample` to `/webroot/index.php` and update the file (you can use this [template](https://github.com/bedita/boilerplate/blob/master/webroot/index.php))
- Remove from `.gitignore` the `webroot/index.php` rule, and add `config/paths.php`

# Do not `git pull` on your deploy server until...

you have created a `path.php` in the remote `/config` folder (you can use this [template](https://github.com/bedita/boilerplate/blob/master/config/paths.php.sample)), and **CHECKED THE CORRECT REFERENCES!**

***


# Coding Styles

## PHP

We are starting to follow the **PHP Framework Interop Group** guidelines.
Precisely:
* Basic Coding Standard http://www.php-fig.org/psr/psr-1/ 
* Coding Style Guide http://www.php-fig.org/psr/psr-2/ 

With these exceptions and extensions:
 * **Exception**: opening braces for classes and methos MUST be on the same line like
  
   ```php
   class Foo extends Bar {

       public function sampleFunction($a, $b = null) {
           //method body  
       }

   }
   ```
 * Property names MUST be declared in `camelCase`
 * String Literals MUST be like
   
   ```php 
   $a = 'Example String';
   ```
 * String Literals Containing Apostrophes MUST be like 

   ```php 
   $sql = "SELECT id, name from people WHERE name='Andrea'";
   ```
 * Variable Substitution strings SHOULD be like 

   ```php 
   $greeting = "Hello $name, welcome back!";
   ```
 * Arrays containing Strings MUST be like 

   ```php 
   $testArray = array('key' => 'value');
   ```
 * Arrays with many key/values SHOULD be represented like

  ```php
    $sampleArray = array(
        'firstKey' => 'firstValue',
        'secondKey' => 'secondValue',
    );
  ```

Our code at the moment doesn't follow to all these guidelines, but will in the future.


## Javascript

This is document is a modified version of https://github.com/rwaldron/idiomatic.js

## Table of Contents

 * [Whitespace](#whitespace)
 * [Beautiful Syntax](#spacing)
 * [Practical Style](#practical)
 * [Naming](#naming)
 * [Chaining] (#chaining)

1. <a name="whitespace">Whitespace</a>
  - Never mix spaces and tabs.
  - When beginning a project, before you write any code, choose soft indents (4 spaces), consider this **law**.
 - If your editor supports it, always work with the "show invisibles" setting turned on.

2. <a name="spacing">Beautiful Syntax</a>

    A. Parens, Braces, Linebreaks

    ```javascript

    // if/else/for/while/try always have spaces, braces and span multiple lines
    // this encourages readability

    // 2.A.1.1
    // Examples of really cramped syntax

    if(condition) doSomething();

    while(condition) iterating++;

    for(var i=0;i<100;i++) someIterativeFn();


    // 2.A.1.1
    // Use whitespace to promote readability

    if (condition) {
      // statements
    }

    while (condition) {
      // statements
    }

    for (var i = 0; i < 100; i++) {
      // statements
    }

    // Even better:

    var i,
      length = 100;

    for (i = 0; i < length; i++) {
      // statements
    }

    // Or...

    var i = 0,
      length = 100;

    for (; i < length; i++) {
      // statements
    }

    var prop;

    for (prop in object) {
      // statements
    }


    if (true) {
      // statements
    } else {
      // statements
    }
    ```


    B. Assignments, Declarations, Functions (Named, Expression, Constructor)

    ```javascript

    // 2.B.1.1
    // Variables
    var foo = 'bar',
      num = 1,
      undef;

    // Literal notations:
    var array = [],
      object = {};


    // 2.B.1.3
    // var statements should always be in the beginning of their respective scope (function).
    

    // Bad
    function foo() {

      // some statements here

      var bar = '',
        qux;
    }

    // Good
    function foo() {
      var bar = '',
        qux;

      // all statements after the variables declarations.
    }
    ```
 
    ```javascript

    // 2.B.2.1
    // Named Function Declaration
    function foo(arg1, argN) {

    }

    // Usage
    foo(arg1, argN);


    // 2.B.2.2
    // Named Function Declaration
    function square(number) {
      return number * number;
    }

    // Usage
    square(10);

    // Really contrived continuation passing style
    function square(number, callback) {
      callback(number * number);
    }

    square(10, function(square) {
      // callback statements
    });


    // 2.B.2.4
    // Constructor Declaration
    function FooBar(options) {
      this.options = options;
    }

    // Usage
    var fooBar = new FooBar({a: 'alpha'});

    fooBar.options;
    // {a: 'alpha'}
    ```


    E. Quotes

    Use ALWAYS single quotes for strings

    
   F. Booleans
   
    ```javascript
    // 4.2.2
    // Booleans, Truthies & Falsies

    // Booleans:
    true, false

    // Truthy:
    'foo', 1

    // Falsy:
    '', 0, null, undefined, NaN, void 0
    ```



5. <a name="practical">Practical Style</a>

    ```javascript

    // 5.1.1
    // A Practical Module

    (function(global) {
      var Module = (function() {

        var data = 'secret';

        return {
          // This is some boolean property
          bool: true,
          // Some string value
          string: 'a string',
          // An array property
          array: [1, 2, 3, 4],
          // An object property
          object: {
            lang: 'en-Us'
          },
          getData: function() {
            // get the current value of `data`
            return data;
          },
          setData: function(value) {
            // set the value of `data` and return it
            return (data = value);
          }
        };
      })();

      // Other things might happen here

      // expose our module to the global object
      global.Module = Module;

    })(this);

    ```

    ```javascript

    // 5.2.1
    // A Practical Constructor

    (function(global) {

      function Ctor(foo) {

        this.foo = foo;

        return this;
      }

      Ctor.prototype.getFoo = function() {
        return this.foo;
      };

      Ctor.prototype.setFoo = function(val) {
        return (this.foo = val);
      };


      // To call constructor's without `new`, you might do this:
      var ctor = function(foo) {
        return new Ctor(foo);
      };


      // expose our constructor to the global object
      global.ctor = ctor;

    })(this);

    ```



6. <a name="naming">Naming</a>


    ```javascript

    // 6.A.3.3
    // Naming functions, objects, instances, etc

    camelCase; function and var declarations


    // 6.A.3.4
    // Naming constructors, prototypes, etc.

    PascalCase; constructor function


    // 6.A.3.6
    // From the Google Closure Library Style Guide

    functionNamesLikeThis;
    variableNamesLikeThis;
    ConstructorNamesLikeThis;
    EnumNamesLikeThis;
    methodNamesLikeThis;
    SYMBOLIC_CONSTANTS_LIKE_THIS;

    ```

7. <a name="chaining">Chaining</a>

 From [jQuery style guide](https://contribute.jquery.org/style-guide/js/#chained-method-calls): 
> when a chain of method calls is too long to fit on one line, there must be one call per line, with the first call on a separate line from the object the methods are called on.
> If the method changes the context, an extra level of indentation must be used.

 ```javascript
 // Bad
 func1().func2().func3().func4();

 // Good

 // two functions can be placed consecutively
 func1().func2(); 

 // three or more functions (chain on new line with indentation)
 func1()
     .func2()
     .func3()
     .func4();

 // jQuery example changing context
 $('#foo')
    .addClass('bar')
    .children()
        .css('background-color', 'red');
 ```


----------

This document is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/3.0/deed.en_US">Creative Commons Attribution 3.0 Unported License</a>.<br />Based on a work at <a xmlns:dct="http://purl.org/dc/terms/" href="https://github.com/rwldrn/idiomatic.js" rel="dct:source">github.com/rwldrn/idiomatic.js</a>.

***
