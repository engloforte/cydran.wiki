# Stage Initialization


### Placing Components

A Parent template will have Regions where it can place "child" components.  The following pseudo code shows how to place components 3 different ways.
```javascript
	// Stage/Registry Setup (typically in Main.js)
		...
		.withPrototype("k_Child", Child);
		...
```

```html
	// Child Template: t_Child (typically in child.js)
	<template id="t_Child">
		<span>Child Template</span>
	</template>
```
```javascript
	// Child Class: c_Child (typically in child.html)
	class c_Child extends Component {
		constructor () {
			const TEMPLATE = document.querySelector("#t_Child").innerHTML.trim();
			super(TEMPLATE);
		}
	}
```

```html
	// Parent Template: t_Parent (typically in parent.html)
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
	// Parent Class: c_Parent (typically in parent.js)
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