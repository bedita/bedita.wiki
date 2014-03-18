# PHP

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
   $testArray = array('key'  => 'kalue');
   ```
 * Arrays with many key/values SHOULD be represented like

  ```php
    $sampleArray = array(
        'firstKey' => 'firstValue',
        'secondKey' => 'secondValue',
    );
  ```

Our code at the moment doesn't follow to all these guidelines, but will in the future.


# Javascript


We follow Idiomatic.js coding styles https://github.com/rwaldron/idiomatic.js/ with some exceptions and custom guidelines specified in our [BEdita JS coding style](https://github.com/bedita/bedita/wiki/BEdita-Javascript-Coding-Style) page.

As a rule of thumb we try to follow PHP guidelines defined above also in Javascript when applicable.


# HTML / Smarty templates

TODO

# CSS

TODO
