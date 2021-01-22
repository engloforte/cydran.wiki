NOTE: DO NOT USE MESSAGING WHEN YOU SHOULD USE ASYNC OR JQUERY DEFERRED CALLS!
NOTE: If the messaging is starting to seem really hard to get back to the originator, then it may be time for async calls!

Messaging allows Components and other JavaScript Objects to communicate.  When a message is broadcast, it **immediately ** executes all registered functions.  If no functions are registered, no functions are executed. The function's only parameter is the payload from the message.

Conceptually, PubSub stores the message/channel key and the listener function in a list. When a broadcast happens, PubSub iterates the list looking for matching message/channels.  For each message/channel match it executes the corresponding listener function with the message payload as the function's parameter.

Minimum Requirements:

1) Access to the pubSub Object (part of every component)
1) One or more listener functions (usually "wired-up" in the component constructor)
1) One or more transmissions (message, broadcast or broadcastGlobally)

### The Wire-Up
For messages to be routed correctly, they are "wired" to a function.  the Pubsub object converts Message/Channel pair into an executing function and passes along the payload.

1. ***``Message Type``*** - string
1. ***``Channel Name``*** - string
1. ***``Invoke Function``*** - function to execute

		this.on('messageType').forChannel('channelName').invoke(this.myFunction);

Example Fragment:

		myClass extends cydran.Component(
			constructor() {
				...
				// Typical wire-up construction
				this.on('messageType').forChannel('channelName').invoke(this.myFunction);
				...
			}
			...
			myFunction(payload) {
				// do something
			}
		}
				

### The Broadcast

There are 3 types of broadcasts: message, broadcast and broadcastGlobally. 
"message" is used focus communication directly at a Component.  

		// only myObject will recieve the message
		myObject.message("channelName", "messageType", { payloadProperty1: 'prop1'});

"broadcastGlobally" is used to message ALL components. 


		// all Components will the message
		this.broadcastGlobally("channelName", "messageType", { payloadProperty1: 'prop1'});

Parts of a Message:

1. ***``Message Type``*** - string
1. ***``Channel Name``*** - string
1. ***``Payload``*** - any object (number, string, array, object, ...)

		this.broadcastGlobally("channelName", "messageType", { payloadProperty1: 'prop1'});

### Observations

* parameter positions are switched in the wiring and the broadcasting.

		broadcastGlobally("channelName", "messageType", payload); // Channel First
		on.('messageType').forChannel("channelName").invoke(fn);  // Message First

* Messages are handled immediately
* Invoke Functions return value will always be lost (so don't try to return a value)
* Example:

		class myClass extends Component {
			constructor() {
				super(TEMPLATE_STRING);
				
				// listening for broadcast messages
				this.on("messageType").forChannel("channelName").invoke(this.myInvokeFunction);
			}
		
			sendMessage() {
				// publish a message directly
				this.message("channelName", "messageType", '');
				// broadcast a message
				this.broadcast("channelName", "messageType", { payloadProperty1: 'prop1'});
				// broadcast a message in the Cydran global scope
				this.broadcastGlobally("channelName", "messageType", [ 'element1', 'element2' ]);
			}
			
			myFunction(payload) {
				console.log(payload);
			}
    
    	}
		
[//]: # (New List)

	// An example of sending a message directly to the parent.
	this.parent.getParent().message('messageType? or channelName?', "digest");

?? If the payload is modified by one of the first functions, do the later functions get the modified payload? Or does each function get a copy of the payload? ??