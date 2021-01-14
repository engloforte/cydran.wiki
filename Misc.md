Ways to configure an object:
1) Constructor (Hard-coded or Via Programmatic Instantiation)
2) Messaging this.on.forChannel.Invoke
3) Get from Somewhere (ex. this.parent.getName() )
4) Event this.on(Events.AFTER_PARENT_ADDED).Invoke (can requets\get, but only once)

Ways to update object:
1) Constructor (only once)
2) Event this.on(Events.AFTER_PARENT_ADDED).Invoke (only once)
3) Message this.on.forChannel.Invoke (only on external stimulus)
4) External Call to Function (REQUIRES function trigger $apply)
5) External Set on Value (no $apply trigger)
6) Watch (Constraints?)

Change Value in Object:
1) init: set from constructor property
2) external: set internal JS property directly
3) external: call internal JS setter function directly
4) event: this.on.forChannel.Invoke
5) event: this.on(Event).Invoke
6) event: watch
7) internal: get external JS property
8) internal: call external JS getter function 
