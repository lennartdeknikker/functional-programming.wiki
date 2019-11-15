# What is functional programming?
In his article 'Master the JavaScript Interview: What is Functional Programming?', Eric Elliott gives us the following definition on functional programming:

> *Functional programming* (often abbreviated FP) is the process of building software by composing **pure functions**, avoiding **shared state**, **mutable data**, and **side-effects**. Functional programming is **declarative **rather than **imperative**, and application state flows through pure functions. Contrast with object oriented programming, where application state is usually shared and colocated with methods in objects. (1)

JavaScript is both an object-oriented and functional programming language. It's a procedural programming language that has support for both object-oriented programming (OOP) using prototypes as well as functional programming (FP). (2) To understand the differences it's necessary to give a definition of object-oriented programming as well.

> Object-oriented programming (OOP) is a software programming model constructed around objects. This model compartmentalizes data into objects (data fields) and describes object contents and behavior through the declaration of classes (methods). (3)

There's a lot of terms in both the definitions that need more explanation. In the next part, I'll go over all these terms and try to clear things up.

## Pure functions
Sitepoint gives says the following about pure functions:
> A pure function is a function where the return value is only determined by its input values, without observable side effects. This is how functions in math work: Math.cos(x) will, for the same value of x, always return the same result. Computing it does not change x. It does not write to log files, do network requests, ask for user input, or change program state. It’s a coffee grinder: beans go in, powder comes out, end of story. 

> When a function performs any other “action”, apart from calculating its return value, the function is impure. It follows that a function which calls an impure function is impure as well. Impurity is contagious. (4)

## Avoiding shared state
Zachary Shute gives a lot of in depth information on JavaScript in his book Advanced JavaScript. On avoiding shared states in functional programming he wrote:

> A shared state is any variable, object, or memory space that exists in a shared scope. Any non-constant variable used by multiple separate scopes, including the global scope and closure scopes, is considered to be in a shared state. In functional programming, shared states should be avoided. A shared state prevents a function from being pure. When the shared state rule is violated and the program modifies a variable, a side effect is created. In OOP, shared states are often passed around as objects. OOP functions may modify the shared state. This is very much against functional programming rules.(5)

## Mutable data
> A mutable object is an object whose state can be modified after it is created. An immutable object is an object whose state cannot be modified after it is created. Examples of native JavaScript values that are immutable are numbers and strings. Examples of native JavaScript values that are mutable include objects, arrays, functions, classes, sets, and maps.

> What we see is that for mutable values, updating state applies across all references to that variable. So changing a value in one place, changes it for all references to that object. For the immutable data types, we have no way of changing the internal state of the data, so the reference always gets reassigned to a new object. The biggest implication of this is that for immutable data, equality is more reliable since we know that a value’s state won’t be changed out from under us. (6)

## Side-effects
> A side effect is any secondary effect or reaction that comes from an action we take. Side effects can be either good or bad, but are generally unintended. In functional programming, side effects are any state change that can be seen outside of a function call, with the exception of the function return value. According to the rules of functional programming, functions are not allowed to modify any states outside of the function. If the function modifies a state, intentionally or unintentionally, this is considered a side effect because it breaks the tenets of functional programming.

> Side effects are bad because they make a program more complex. As discussed earlier, shared states increase program complexity. Side effects in functions modify shared states and therefore increase complexity. Side effects, intentional or otherwise, can make code much harder to test and debug. (7)

## declarative vs imperative
> To frame the discussion, imperative code is where you explicitly spell out each step of how you want something done, whereas with declarative code you merely say what it is that you want done. In modern JavaScript, that most often boils down to preferring some of the late-model methods of Array and Object over loops with bodies that do a lot of comparison and state-keeping. Even though those newfangled methods may be doing the comparison and state-keeping themselves, it is hidden from view and you are left, generally speaking, with code that declares what it wants rather being imperative about just how to achieve it. (8)

### Sources
1. Elliott, E. (2017, January 4). _Master the JavaScript Interview: What is Functional Programming?_ Retrieved November 7, 2019, from https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0
2. Kenneth, R. (2018, April 26). _JavaScript is Object oriented or Functional programming language?_ Retrieved November 7, 2019, from https://www.quora.com/JavaScript-is-Object-oriented-or-Functional-programming-language
3. Techopedia. (2019). _What is Object-Oriented Programming (OOP)? - Definition from Techopedia_. Retrieved November 7, 2019, from https://www.techopedia.com/definition/3235/object-oriented-programming-oop
4. Brasseur, A. (2014, September 17). _Functional Programming: Pure Functions_ — SitePoint. Retrieved November 8, 2019, from https://www.sitepoint.com/functional-programming-pure-functions/
5. Shute, Z. (2019). _Functional programming_. In Advanced JavaScript: Speed up web development with the powerful features and benefits of JavaScript. Birmingham, England: Packt Publishing.
6. McCormick, B. (2016). _What are mutable and immutable data structures?_. Retrieved November 8, 2019, from https://benmccormick.org/2016/06/04/what-are-mutable-and-immutable-data-structures-2
7. Shute, Z. (2019). _Functional programming_. In Advanced JavaScript: Speed up web development with the powerful features and benefits of JavaScript. Birmingham, England: Packt Publishing.
8. Hall, C. (2019, February 11). _Imperative vs Declarative JavaScript_. Retrieved November 8, 2019, from https://codeburst.io/imperative-vs-declarative-javascript-8b5e45a602dd

# My experiences with functional programming
Along the way I tried to make my scripts more and more functional. At first it was hard to change old habits, like using variables across scopes. When I got the hang of it though, it became more natural to write functions in the right way. I found out it made my code much more comprehensible, but also easier to recycle. It became easy to see what functions worked similarly and how to make the code more efficient. I have not split up my code in different modules yet, but it became more clear to me how that would work and why functional programming would benefit modularity.

## Code example
This is a simple example used in my script that cleans the extent data. It's pure since the only variable it changes is the one it's called on. Therefore there are no side effects and no changes in mutable or shared states either.
```
const removeTextBetweenBrackets = x => x.replace(/ *\([^)]*\) */g, '');
```
