This repo contains a crate, which is inspired by [ThePrimeagen](https://www.youtube.com/@ThePrimeagen) (Insporation: https://www.youtube.com/watch?v=tYQyh1tjSFc). He dispribing a feature/tool he build for his own game. In essence the logic he added was to get agents the posibility to start playing the game over JSON messeages send between a server an client architecture of  his game. 

This lead me to build a simalar system. The Core idea is that you build mark entities in bevy with an ID and register al action that could be made (click a button, position a camera, ...). Then you need a little host application. This App starts your Game with a Feature so all the automation is active and the console is the control panel of the game. An agent our you can now write Messages in to the console and get answers from the game.

This feature makes it possible to run either deterministic or via an agent you game. there also is a feauture you can trun on, recording a session. this allows you to replay the exact same action and you can check if all is the same. 

Currently not all is testd and implemented. The current state is wroughter minimal and i need more time to implement more logic. 
currently it is possible to change cameras and camera states (position, loo at angle), you can take pictures of the current camera or window that get rendered. you also can interacte with ui elements like buttons. 

Last feautre that is currently implemented. if the Game crashes or code runs into an error, the Host application automaticly creates a github issue, if there ist not already one withthis exact error code.

in future i also will implement:
- text input, 
- mouse drag and drop (slider or camera rotation action)
- keyboard controll like wasd for player movement
