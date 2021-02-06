## Registry
The registry is a global utility that allows easy access to functions, objects and properties from any Curran object..
The registry key is unique and if a duplicate key is added it will... 

	// Sample Registration of MyClass using myKey:
	builder.withSingleton('ConstructorParam1', ConstructorParam1, /* No Constructor Paramters */)
	builder.withSingleton('myKey', MyClass, [ 'ConstructorParam1' ]) // One constructor Parameter


	// The above code is similar to the following.
	window.ConstructorParam1 = new ConstructorParam1();
	window.myKey = new MyClass(window.ConstructorParam1)

### Objects

``WithSingleton`` - registers a new utility.  The first get call will instantiate a new object and return it.  All subsequent calls return the original object.

	// Create Registry Key
 	Stage.withSingleton('myKey1', MyClassToBeInstantiated)
	
	// Creates MyClassObject from new MyClassToBeInstantiated 
	let MyClassObject = this.get('myKey1');
	
	// Returns previously created MyClassObject
	let MyClassObjectCopy = this.get(myKey1');

``WithPrototype`` - register a new utility.  A new object is created each time get is called.

	// Create Registry Key
 	Stage.withPrototype('myKey1', MyClassToBeInstantiated)
	
	// Creates MyClassObject1 from new MyClassToBeInstantiated 
	let MyClassObject1 = this.get('myKey1');
	
	// Creates MyClassObject2 from new MyClassToBeInstantiated
	let MyClassObject2 = this.get(myKey1');

Key, object, list of parameters to pass to constructor
		
``withScopeItem`` - A function or property to be used in the template.

	// Create Registry Key
	Stage.withScopeItem('upper', (str: string) => str.toUpperCase())
	
	// Template Fragment
	... [[ upper("mYnAmE") ]] ...
	
	// Renders
	... MYNAME ...
	
		or if used in withInitializer
		
	// Inside withInitializer callback function
	stage.withCapability(scopeItemCapability)
	
``withInitializer`` - Allows the initialization to happen in pieces.  A package can add its registry items to the registry and initialize things that are needed for it to perform correctly.

	// Main Stage Builder
	const stage = builder("body")
		.withDebugLogging()
		.withCapability(initPackage)
		.withInitializer((stage) => {
			stage.setComponent(new App());
			window.PackageObj2 = this.get('myKey2');
			console.log('Stage Initialized');			
		})
		.build();

	stage.start();
	
	// Package Builder
	function initPackage(stage) {
		stage
			.withSingleton('myKey1', PackageObj1ToBeInstantiated)
			.withPrototype('myKey2', PackageObj2ToBeInstantiated)
			.withInitializer((stage) => {
				window.PackageObj1 = this.get('myKey1');
				console.log('Package Initialized');
			}
	}

	// Output
	Package Initialized
	Stage Initialized

### Capabilities (Functions)
``WithCapability`` - This gives modules the ability to add to the registry and do initialization as a unit when additional functions/objects/properties/features are added

### Properties

  	builder.withProperties({
  		"cydran.production.enabled": false,
  		"custom.property1": "xyz1"
  	})

  	builder.withProperties({
  		"cydran.production.enabled": true,
  		"custom.property2": "xyz2"
  	})
	
	this.getProperties().get('cydran.production.enabled'); // returns true
	this.getProperties().get('custom.property1'); // returns xyz1
	this.getProperties().get('custom.property2'); // returns xyz2


