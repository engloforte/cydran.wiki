Ways to configure an object:
1) Constructor
2) Messaging this.on.forChannel.Invoke
3) Get from Somewhere (ex. this.parent.getName() )
4) Event this.on(Events.AFTER_PARENT_ADDED).Invoke

Ways to get data:
1) Constructor (only once)
2) Event this.on(Events.AFTER_PARENT_ADDED).Invoke (only once)
3) Message this.on.forChannel.Invoke (only on external stimulus)
