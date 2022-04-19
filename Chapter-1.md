## What is functional programming? 
* Functional programming is organizing side effects, having no side effects is a utopia so is not realistic.

* Side effects are anything a function does other than returning a value or modifying a global state. 

* Pure functions are functions that depend only on their arguments, a similar concept of pure functions is mathematical functions.

* The skillset that any functional programmer would say is important is the distinction between actions, calculations, and data.

## The three categories of code in FP
* **Actions:** Anything that depends on when it is run or how many times it is run, or both. 

* **Calculations:** Computations from input to output. They always give the same output when you give the same input. 

* **Data:** Is not executable code, recorded facts about events.

## How does differentiating between actions, calculations, and data help us? 
FP works great for a distributed system, and most software written today is distributed. FP has a set of tools for working with actions to make them safer.


