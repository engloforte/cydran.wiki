# Stage Initialization


### Placing Components
	// Stage (Registry) Setup 
		...
		.withPrototype("k_Child", Child);
		...
		

	// Child Template: t_Child
	<template id="t_Child">
		<span>Child Template</span>
	</template>


	// Child Class: c_Child
	class c_Child extends Component {
		constructor () {
			const TEMPLATE = document.querySelector("#t_Child").innerHTML.trim();
			super(TEMPLATE);
		}
	}

	// Parent Template: t_Parent
	<template id="t_Parent">
		<div>

			<!-- Method1 - Region (Manual): r_Child1 -->
			<script type="cydran/region" c:name="r_Child1"></script>
			
			<!-- Method2 - Region (Manual): r_Child2 -->
			<script type="cydran/region" c:name="r_Child2"></script>
			
			<!-- Method3 - Load from Registry: k_Child -->
			<script type="cydran/region" c:component="k_Child"></script>
				
		</div>
	</template>

	// Parent Class: c_Parent
	class c_Parent extends Component {
		constructor() {
			const TEMPLATE = document.querySelector("#t_Parent").innerHTML.trim();
			super(TEMPLATE);
			
			// Method1 - Instantiate Child and Load Region r_Child1
			this.setChild("r_Child1", new Child());
			
			// Method2 - Load Region r_Child2 from Registry
			this.setChildFromRegistry("r_Child2", "k_Child");
			
			// Method3 - Auto Loaded from Registry
			// Nothing required here because the "c:component" auto loads key "k_Child" into the unnamed region
		}
	}
