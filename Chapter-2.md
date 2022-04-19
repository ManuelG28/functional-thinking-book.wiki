## Stratified design 
Using functional thinking, we can learn how to organize the code to minimize the cost of making changes. 

We can draw a spectrum, the bottom path would be the stuff that changes the least frequently (Tech stack, frameworks, languages), the middle path would be the domain rules, Then on the top, we have the business rules. It is important to remember that each layer is built on layers beneath it.

## Timeline diagrams
We use the timeline diagram to understand how actions will execute over time, since actions can depend on when you are running them or how you are running them, you could struggle with parallelizing because we need to make sure that they run in the right order.

However, timelines need to be independent of order, just because an action usually takes the longest doesn't mean it always does. The timelines need to get a good result every time.

## Cutting the timeline
A good way to coordinate multiple timelines is by cutting them. We can implement a higher-order operation, each of these timelines will do work independently, then wait for each other to finish when they are done. 

With this pattern, it doesn't matter which timeline would finish first. An important word that I have found in this lecture was 'await'
Cutting the timeline gives us the opportunity to isolate which actions can be done in parallel and which happen in sequence. 
