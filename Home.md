![alt text](https://i.imgur.com/S1QkH9d.png "kyperbox layout")

## Brief Summary

Kyperbox just holds `GameStates` that are created through tmx(tiled maps) files.
In itself it is not very useful, but with logic in your code you can switch/pop/push Game States to control the flow of your game until it is no longer running.

### GameStates

`GameStates` are in charge of their own assets(sprites,animations,sounds,music,shaders and EVEN MORE tmx maps lol).

`GameStates` can be displayed one at a time or can be loaded or 'pushed' onto one another and run concurrently.  This allows for things like overlays, in game menus, or even overworld maps to be loaded as separate states(tmx maps). 

Each `GameState` has its own `StateManasger` that serves to access all its `GameLayers` and their objects as well as adding `LayerSystems` to those layers. They can also be used to add and execute state-wide logic in the update method. States can share the same instance of a `StateManager` but be aware the the one it was added to last will take priority. 

Each `GameState` has four Layers `UiLayer,ForeGround,Playground, and Background` all of them can be used to hold objects with the ui_layer being special in that it can also load ui elements such as buttons and labels. 

### GameLayers

`GameLayers` consist of `LayerSystems` that perform logic on the layer itself or its' `GameObjects`. They get notified when objects are added or removed in the layer. Each Gamelayer consists of its own coordinate system and has a `LayerCamera` available to it.

### GameObjects 
`GameObjects` are just that. Objects that can be added to layers to be displayed. They contain `Object Controllers` which are fat Components that can hold data and logic that interacts with the object itself or `LayerSystems` attached to this layer. 

### Input
Each `input` is a String identifier that corresponds to a float value. If the value is non-zero then this input is considered pressed. Each `input` can have an unlimited amount of `InputMappings`. 

`InputMappings` contain logic to change the value of an `input`. There is KeyboardMappings which can map to keys on a keyboard. There is MouseMappings which can map to buttons on a mouse. There is even GameControllerMasppings that can map to inputs from a supported GameController. This allows us to have multiple mappings for a single input and also remap them if we want to.  

