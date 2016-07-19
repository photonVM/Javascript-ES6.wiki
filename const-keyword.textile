                                                  **const keyword**

"const" keyword in ES6 is used to declare immutable variables. This is not something new to ES6. It was completely possible to declare immutable variables in ES5. But it had to be done in a really verbose manner by using the __object.defineProperty__ keyword and setting the __writable__ property to null as follows:

<pre><code><pre><code>
Object.defineProperty(typeof global === "object" ? global : window,'immutable5',{
configurable: false,
enumerable: false,
writable: false,
value:'I am immutable by ES5'});
</code></pre></code></pre>

However in ES-5 immutable variables can be defined in a simple manner as follows:

<pre><code><pre><code>
const immutable6 = 'I am immutable by ES6'; 
</code></pre></code></pre>

