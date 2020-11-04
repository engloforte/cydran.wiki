# Stage Initialization


## Placing Components

### Components (children) are placed into Regions (of the Parent Template)

A Parent template will have Regions where it can place "child" components.  The following pseudo code shows how to place components 3 different ways. 

NOTE: This illustration uses pieces of code from multiple files.  They could all be in the same file, but best practices break them into different files.
```javascript
	// Stage/Registry Setup (e.g. in Main.js)
		...
		.withPrototype("k_Child", Child);
		...
```

```html
	// Child Template: t_Child (e.g. in child.js)
	<template id="t_Child">
		<span>Child Template</span>
	</template>
```
```javascript
	// Child Class: c_Child (e.g. in child.html)
	class c_Child extends Component {
		constructor () {
			const TEMPLATE = document.querySelector("#t_Child").innerHTML.trim();
			super(TEMPLATE);
		}
	}
```

```html
	// Parent Template: t_Parent (e.g. in parent.html)
	<template id="t_Parent">
		<div>

			<!-- Method1 - Region (Manual): r_Region1 -->
	Region 1	<script type="cydran/region" c:name="r_Region1"></script>
			
	Region 2	<!-- Method2 - Region (Manual): r_Region2 -->
			<script type="cydran/region" c:name="r_Region2"></script>
			
			<!-- Method3 - Load from Registry: k_Child -->
	Region 3	<script type="cydran/region" c:component="k_Child"></script>
				
		</div>
	</template>
```
```javascript
	// Parent Class: c_Parent (e.g. in parent.js)
	class c_Parent extends Component {
		constructor() {
			const TEMPLATE = document.querySelector("#t_Parent").innerHTML.trim();
			super(TEMPLATE);
			
			// Method1 - Instantiate Child and Load Region r_Region1
			this.setChild("r_Region1", new Child());
			
			// Method2 - Load Region r_Region2 from Registry
			this.setChildFromRegistry("r_Region2", "k_Child");
			
			// Method3 - Auto Loaded from Registry
			// Nothing required here because the "c:component" 
			//     auto loads key "k_Child" into the unnamed region
		}
	}
```