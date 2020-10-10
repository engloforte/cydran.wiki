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

* <a id="exp-hidden"></a>***``c:hidden``*** - if this evaluates to true, the element is hidden


		// a "hidden" property is added to the span element when m().name.nick.length == 0
		<span c:hidden="m().name.nick.length < 1">{{m().name.nick}}<br /></span>

		// As Rendered in DOM when name.nick = "Goose"
		<span>Goose<br /></span>

		// As Rendered in DOM when name.nick = ""
		<span hidden><br /></span>

	``c:model`` - This syncs the elements "value" property to a variable in cydran model.  Every time the digest cycle is triggered, this is updated.

	``c:style`` - Adds styles to the elements style property.  Elements are added from a key, value pair of object keys.

	{ 'styleToAdd1': booleanExpToAddStyleToAdd1, 'styleToAdd2': booleanExpToAddStyleToAdd1 }

	``c:class``
	{ 'classToAdd1': booleanExpToAddClassToAdd1, 'classToAdd2': booleanExpToAddClassToAdd1 }


* <a id="exp-custom"></a>***``c:[custom]``*** - use of custom [ElementMediator](#concept-elemmed) functionality is availble by extending the Cydran ElementMediator.

		<div c:markdown="m().mdvalue"></div>

* <a id="exp-on"></a>***``c:on[event]``*** - support of any/all event types is determined by the hardware and browser of the runtime platform. Access to the [raw Javascript event](#concept-reserved) is available through explicit argument or reference.

		<input type="text" c:onblur="m().doWork()" value="{{m().variable}}"></input>
		<!-- or -->
		<a c:onclick="m().doWork($event)">Some Link</a>

* <a id="exp-id"></a>***``c:id``*** - creates a programatic reference to the HTML element the attribute is attached to in a component scoped map for later use inside component logic to help avoid messy or expensive DOM traversals later in the component [lifecycle](#lifecycle).

		<input type="text" c::model="{{m().address.lastName}}" c:id="lastName" />

	Accessible in the component logic as:

		public focusLastName(): void {
			this.forElement("lastName").focus();
    	}

* <a id="exp-checked"></a>***``c:checked``*** - Will the form element (usually radio or checkbox) express a checked status

		<input type="checkbox"
			c:checked="!m().lineEditable"
			c:onchange="m().toggleLineEditable()" />

* <a id="exp-class"></a>***``c:class``*** - The named class (ie. populated) will be added to the HTML "class" attribute if the expression (ie. m().items.length > 0) evaluates "truthy"

		<ul c:class="{populated: m().items.length > 0}"></ul>

* <a id="exp-class"></a>***``c:enabled``*** - HTML "enabled" boolean attribute added or removed based on expression evaluation

		<button c:onclick="m().load()" c:enabled="!m().loading">Run</button>
* <a id="exp-class"></a>***``c:readonly``*** -

		<input type="text"
			c:readonly="!m().lineEditable"
			c:model="m().address.postalCode" />
* <a id="exp-style"></a>***``c:style``*** - CSS style as expressed in evaluated expression inserted into local HTML "style" attribute.

		<div class="container column"
			c:style="{border: '1px solid', borderColor: m().color}"></div>
* <a id="exp-forcefocus"></a>***``c:force-focus``*** - force focus on a specific DOM element.

		<input type="text" c:force-focus="m().focusForced">
* <a id="exp-model"></a>***``c:model``*** - Any modification of the value of the input type will be propagated to the model and visa versa.  Model representations with more than one possible value, such as a multi-select list, should be represented as an Array object.  (See [``c:each``](#exp-each) and [``item``](#exp-value))

		<input type="text" c:model="m().post.title" />


* <a id="exp-if"></a>***``c:if``*** - Certain user stories may express requirements that exceed the capability of default HTML visble or hidden attributes.  Removal of a node from the DOM may be desireable while maintaining a reference/bookmark to desired location of placement if circumstances change.

		<div c:if="!m().hideImage"><img src="pathtoimg.jpg" /></div>



***NOTE: Templates are processed by the browser's Parser so any syntax that the Parser does not understand will loose meaning.  Where this becomes apparent quickly is IE11 does not unerstand the element `<template>`, so in order to use the element `<template>` a polyfill is required.***

