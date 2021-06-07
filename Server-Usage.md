# Server Usage
The server executable can be found in the `server/` folder with the name `server.js`. The server can interact with the client in two ways:
1. REST GET and POST Requests
2. Socket events
Since there's currently no design for REST requests, please use the socket to create new events.

## Creating a game service
To create a game service, start by creating your new `myGameService.js` file in the `services/` folder. Inside, create a class `MyGameService`. **A function that broadcasts events to all client sockets connected to the service is passed into the constructor and should be used to send events to all clients.**

### Define the actions
Create a field called `actions` that maps the name of the actions to the method that handles them. It will look like this:
```
actions = {
  'action-1': this.action1Handler.bind(this),
  'action-2': this.action2Handler.bind(this)
}
```
`action-1` and `action-2` would be actions that are emitted from the client, so make sure these names match the client.

### Add an ID
Give the game service a name:
```
MyGameService.prototype.id = 'my-game'
```

### Hook it up to the Game Manager
At the end of your service file, export the class:
```
module.exports = MyGameService
```

Then, in `gameManager.js`, import your game service
```
const MyGameService = require('./services/myGameService.js')
```
and add it in the games array:
```
const games = [..., MyGameService].reduce(...)
```

## Handling an emitted event
The handler method is equipped with two ways to send events:
1. Respond to the socket that triggered an event
2. Broadcast an event to all connected sockets

### The handler method
Whenever the client triggers an `action` event on the socket, the server will invoke the handler method with two arguments: `(data, socket)`
* `data` is the auxiliary data that is passed in with the socket event
* `socket` is the socket of the client that triggered this event

The `socket` has a few uses:
* `socket.ign` is the String of the client socket's display name
* `socket.emit(eventName, ...args)` sends an event to the client socket with any number of additional arguments

### Broadcasting events
The broadcast function passed into the constructor can be used to broadcast an event to all connected clients:
```
this.broadcastFn(eventName, ...args)
```
where `eventName` is the name of the event, and `args` is any number of arguments that are sent along with the event.