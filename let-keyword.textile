                                                # let keyword

In ES-5 there was only one keyword to declare a variable. The _var_ keyword.
The variables declared using the _var_ keyword have function scope. That is, if a variable is declared with in a function, another variable with same name is declared inside a block, the variable declared inside the block overrides the function variable.

For example in the following code:

<pre><code>
var scope = function() {    
var int = 10;    
if(int < 11){        
var int = 11;        
console.log(`int value from inside ${int}`);   
 }   
 console.log(`int value from outside ${int}`);
}();
</code></pre>

Two variables with the same name <pre><code><pre><code>int</code></pre></code></pre> are declared with in the <pre><code>scope</code></pre> function. One is declared at the function level, and another is declared inside the <pre><code>if</code></pre> block. In languages like Java, we will expect both these variables to operate in different scopes. However, all variables declared with the <pre><code>var</code></pre> keyword, have function scope. Which means, the second <pre><code>int</code></pre> will override the first <pre><code>int</code></pre>. Hence the output of this program will be as follows:

<pre><code>
int value from inside 11
int value from outside 11
</code></pre>

The only way to bring in block scope in javascript was to create a new scope with in the block by creating an self invoking function as follows:

<pre><code>
var scope = function() {    
var int = 10;    
if(int < 11){   
    (function xx(){     
    var int = 11;        
    console.log(`int value from inside ${int}`);
    })();  
 }   
console.log(`int value from outside ${int}`);
}();
</code></pre>
In this case, since <pre><code> int value from inside </code></pre> is executed from within another function, it gets a different scope and it does not affect or get affected by the 
<pre><code>int</code></pre> variable outside the block.

However, this is very verbose. In order to make it easier to declare block scopes, in ES-6 the <pre><code>
let </code></pre> keyword is introduced.

ES-6 example:

<pre><code>
var scope = function() {    
var int = 10;    
if(int < 11){        
let int = 11;        
console.log(`int value from inside ${int}`);    
}    
console.log(`int value from outside ${int}`);
}();
</code></pre>

Since the <pre><code>int</code></pre> variable inside the block is declared using <pre><code>
let</code></pre> keyword, the variable outside does not affect the variable inside.

