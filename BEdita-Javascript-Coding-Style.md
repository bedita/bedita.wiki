### This is document is a modified version of https://github.com/rwaldron/idiomatic.js

## Table of Contents

 * [Whitespace](#whitespace)
 * [Beautiful Syntax](#spacing)
 * [Type Checking (Courtesy jQuery Core Style Guidelines)](#type)
 * [Conditional Evaluation](#cond)
 * [Practical Style](#practical)
 * [Naming](#naming)
 * [Misc](#misc)
 * [Native & Host Objects](#native)
 * [Comments](#comments)
 * [One Language Code](#language)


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
    
    // 2.B.1.4
    // const and let, from ECMAScript 6, should likewise be at the top of their scope (block).
    
    // Bad
    function foo() {
      let foo,
        bar;
      if (condition) {
        bar = '';
        // statements
      }
    }
    // Good
    function foo() {
      let foo;
      if (condition) {
        let bar = '';
        // statements
      }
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

    // 6.A.3.1
    // Naming strings

    `dog` is a string


    // 6.A.3.2
    // Naming arrays

    `dogs` is an array of `dog` strings

    // 6.A.3.3
    // Naming functions, objects, instances, etc

    camelCase; function and var declarations


    // 6.A.3.4
    // Naming constructors, prototypes, etc.

    PascalCase; constructor function


    // 6.A.3.5
    // Naming regular expressions

    rDesc = //;


    // 6.A.3.6
    // From the Google Closure Library Style Guide

    functionNamesLikeThis;
    variableNamesLikeThis;
    ConstructorNamesLikeThis;
    EnumNamesLikeThis;
    methodNamesLikeThis;
    SYMBOLIC_CONSTANTS_LIKE_THIS;

    ```


### Comma First.

Any project that cites this document as its base style guide will not accept comma first code formatting, unless explicitly specified otherwise by that project's author.

----------

<a rel="license" href="http://creativecommons.org/licenses/by/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by/3.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">Principles of Writing Consistent, Idiomatic JavaScript</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/rwldrn/idiomatic.js" property="cc:attributionName" rel="cc:attributionURL">Rick Waldron and Contributors</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/3.0/deed.en_US">Creative Commons Attribution 3.0 Unported License</a>.<br />Based on a work at <a xmlns:dct="http://purl.org/dc/terms/" href="https://github.com/rwldrn/idiomatic.js" rel="dct:source">github.com/rwldrn/idiomatic.js</a>.
