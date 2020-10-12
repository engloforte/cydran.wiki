The Component's job is to populate its template which the browser subsequently renders.  A component requires one "static" template. Although the template placeholders may be modified during the life of the component, the template is never modified after component instantiation.

A user defined Component is an extension of a Cydran Component and is made up of a Template (Visible) and Code (Invisible).

The example below is a bare bones template that will just display "Hello World".

		// Simple Hello World Component
		HelloWorld extends cydran.Component {
			constructor() {
				let MyTemplate = "<div>Hello World</div>";
				super(Mytemplate); 
			}
		}


## Components and Templates with Variables

		HelloWorld extends cydran.Component {
			constructor() {
				let MyTemplate = "<div>{{m().myMessage}}</div>";
				super(Mytemplate); 
				this.myMessage = "Hello World"
			}
		}

Although the 2 components above display exactly the same, the second template uses the {{m().myMessage}} to display the data stored in this.myMessage.


Template Syntax:
     {{ ... }}

[[ ... ]]

m() or model()

v() or value()



The Cydran Component converts templates into a renderable DOM structure and then push into the web document.  Templates are often usually, but can be DOM elements as well. Only string will be discussed here.

Templates are static and are processed using super during component construction.  I like to think of the Template and Component as a Coin with a Front (Template) and Back (Component), because the component controls the Template.  Another analogy to to call the Template a puppet and the Component is the puppet master;

Regions in Template: Regions are template areas that hold other components.  A component can be placed, removed or swapped within a region. To extend the Puppet analogy, the puppet master can't remove the puppets hand, rather the puppet master places something (or nothing) into the puppets hand.  

During the rendering process Curran first processes all aliases and decoratersevaluating all  by evaluating cydran aliases. 

Observations:

1. Templates can only have 1 root element.

	Acceptable Templates
	
	* ``<div><div>Div1</div><div>Div2</div>...</div>``
	
	* ``<div><span>Hello World</span> Whatever you want</div>``
	
	* ``<table><tr><td>Cell 1</td><td>Cell 1</td></tr></table>``
	
	Unacceptable Templates
	
	* ``<div></div> <div></div>``
	

1. Templates evaluate ***``Aliases``*** 
	With 1 exception, aliases are processed during every digest cycle.  If they have changed, the value written to the DOM is updated to reflect the change in data.

	``{{m().myComponentValue}}``
	
1. Templates Element Properties
	
	``c:onclick="m().myFunction()"``

	``

***NOTE: Templates are processed by the browser's Parser so any syntax that the Parser does not understand will loose meaning.  Where this becomes apparent quickly is IE11 does not unerstand the element `<template>`, so in order to use the element `<template>` a polyfill is required.***




## Templates
Templates are strings that Cydran converts into a renderable DOM structure and then push into the web document.  During the rendering process Curran first processes all aliases and decoratersevaluating all  by evaluating cydran aliases. 

Observations:

1. Templates can only have 1 root element.

	Acceptable Templates
	
	* ``<div><div>Div1</div><div>Div2</div>...</div>``
	
	* ``<div><span>Hello World</span> Whatever you want</div>``
	
	* ``<table><tr><td>Cell 1</td><td>Cell 1</td></tr></table>``
	
	Unacceptable Templates
	
	* ``<div></div><div></div>``
	

1. Templates evaluate ***``Aliases``*** 
	With 1 exception, aliases are processed during every digest cycle.  If they have changed, the value written to the DOM is updated to reflect the change in data.

	``{{m().myComponentValue}}``
	
1. Templates Element Properties
	
	``c:onclick="m().myFunction()"``

### Template Construction


***NOTE: Templates are processed by the browser's Parser so any syntax that the Parser does not understand will loose meaning.  Where this becomes apparent quickly is IE11 does not unerstand the element `<template>`, so in order to use the element `<template>` a polyfill is required.***

