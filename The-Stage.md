Stage Initialization


### Placing Components
```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
```diff
	// Stage Setup 
	![#f03c15](https://via.placeholder.com/200/f03c15/000000?text=+)
		...
		.withPrototype("k_Child", Child);
		...
		


	<template id="t_Child">
		<span>Child Template</span>
	</template>

	class c_Child extends Component {
		constructor () {
			const TEMPLATE = document.querySelector("#t_Child").innerHTML.trim();
			super(TEMPLATE);
		}
	}

	<template id="t_Parent">
		<div>
		
			<script type="cydran/region" c:name="r_Child1">
			<!-- Loaded Manually From Parent -->
			</script>
			
			<script type="cydran/region" c:name="r_Child2">
			<!-- Loaded Manually Using Registry From Parent -->
			</script>
			
			<script type="cydran/region" c:component="k_Child">
			<!-- Auto Load From DirectRegistry-->
			</script>
				
		</div>
	</template>

	class c_Parent extends Component {
		constructor() {
			const TEMPLATE = document.querySelector("#t_Parent").innerHTML.trim();
			super(TEMPLATE);
			
			// Load r_Child1 Manually
			let Child1 = new Child();
			this.setChild("r_Child1", Child1);
			
			// Load Manually from Registry
			this.setChildFromRegistry("r_Child2", "k_Child");
			
			// 
		}
	}
```
