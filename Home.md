# Cydran: Getting Started

## The Basics

[Messaging](https://github.com/engloforte/cydran/wiki/Messaging) - Messaging allows Components and other Javascript Objects to communicate. 

[Registry](https://github.com/engloforte/cydran/wiki/Registry)

The Registry allows objects to request new objects without concern for configuring or maintaining the requested object.  Although there are multiple ways to register items, the withSingletons and withPrototype are of note, because withPrototype gives you a brand new object every time, while withSingleton holds on to the object the first time it is created and always gives you back the same object.

[Components & Templates](https://github.com/engloforte/cydran/wiki/Components-&-Templates)

Components are the building blocks of the web page in Cydran.  They have one job and one job only.  It is to fill the template with javascript data and render it to the web page.  In order to do this, they listen for messages, and then take the payload from the message and update their javascript and then render the updates to the web page.

Components are Configured via the Registry with static/immutable values.  AFTER Component instantiation, they are initialized with variable values.

[The Stage](https://github.com/engloforte/cydran/wiki/Stage-Initialization)

In order for cydran to work with other objects, they must only work on the DOM elements they are given.  The initialization accepts a single dom element.  all cydran rendering happens withing that one element.  A stage is isolated and only knows about what is inside.  It cannot see what is outside of the initalizing element.  Stage Initialization typically follows the following build process: 1) provide a DOM element 2) setup logging level 3) load registry with objects 4) Initialize startup objects 5) Build the stage 6) Display (or Start) the stage.

[Digest Cycle]

The digest cycle is what ensures the Component and Rendered Template to stay in sync.  For example, if a variable in the component changes, it needs to be reflected in the Rendered Template.  If an input box is modified, then the Component's value needs to be updated.  The digest cycle is what Cydran uses to ensure that both are continually in sync.

[Cydran Overview](https://github.com/cydran/cydran/wiki/Overview)
## Critical Javascript Principles

### Immutable Data
### Dependency Injection
### This