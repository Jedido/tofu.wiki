# Creating a Game
The game should be created in a folder named after the name of the game located in `src/components/`. The main component should be `ExampleGame.vue`.

## Hooking up the Game
In `RoomSelecion.vue`, add a new game inside of the games array:
```
games: [
  ...,
  { name: 'MyGame', scene: 'mygame' }
]
```

In `App.vue`, import your game in the components:
```
components: {
  RoomSelection,
  EventLog,
  ...,
  ExampleGame: defineAsyncComponent(() => import('./components/example/ExampleGame.vue'))
}
```
Finally, in the Vue HTML, add your scene in the `<main class="content">` tag:
```
<ExampleGame v-else-if="scene === 'example'" :socket="socket" />
```
Optionally, you can also bind the `gameWidth` if you would like to use it.

## Using the Socket
The `socket.js` mixin adds a few methods:
- `this.on(eventName, handlerFn)`: whenever the `<gameId>-eventName` event is triggered, invoke the handlerFn. Any number of arguments can be passed in based on the data received from the server.
- `this.emit(eventName, data)`: emits the `<gameId>-eventName` event to the server with the given data.
- `this.off(eventName, handlerFn)`: stops listening to the event.

Add (`this.on`) listeners in either the `created()` or `mounted()` hook. Similarly, be sure to remove (`this.off`) all listeners added in the `unmounted()` hook.

