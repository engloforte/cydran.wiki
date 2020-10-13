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

* ***``c:class``***

	Trivial

		// Adds classToAdd because expression is true
		// Skips classToSkip because expression is false
		<div c:class="{ classToAdd: true, classToSkip: false}"></div>

		// HTML Renders
		<div class="classToAdd"></div>

	Typical

		// Notice the single quotes around 'when-greater_than-5'
		// This is because the parser will evaluate 'when' - 'greater_than' - 5 and error out.
		<div c:class="{ classWhenValIsFive: m().val==5, 'when-greater_than-5': m().val>5 }"></div>

		// When val == 5 HTML renders
		<div class="classWhenValIsFive"></div>

		// When val == 6 HTML renders
		<div class="when-greater_than-5"></div>


	With HTML Class

		// Can be combine with the regular class property
		<div class="myClass" c:class="{ cydranClass: m().val==5 }></div>

		// When val==5 HTML renders
		<div class="myClass classWhenValIsFive"></div>

		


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

