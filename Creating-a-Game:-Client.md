# Creating a Game
The game should be created in a folder named after the name of the game located in `src/components/`. The main component should be `ExampleGame.vue`.

## Hooking up the Game
In `RoomSelection.vue`, add a new game inside of the games array:
```
games: [
  ...,
  { name: 'MyGame', scene: 'mygame' }
]
```

In `Scene.vue`, add your game in the activeScene method:
```
activeScene() {
  switch (this.$store.state.scene) {
    case "select":
      return RoomSelection
    case "minesweeper":
      return defineAsyncComponent(() =>
        import("./minesweeper/MinesweeperGame.vue")
      )
    ...
    case "example":
      return defineAsyncComponent(() => import('./components/example/ExampleGame.vue'))
  }
  return null
}
```

## Using the Socket
The `socket.js` mixin adds a few methods:
- `this.on(eventName, handlerFn)`: whenever the `<gameId>-eventName` event is triggered, invoke the handlerFn. Any number of arguments can be passed in based on the data received from the server.
- `this.emit(eventName, data)`: emits the `<gameId>-eventName` event to the server with the given data.

Add (`this.on`) listeners in either the `created()` or `mounted()` hook.

