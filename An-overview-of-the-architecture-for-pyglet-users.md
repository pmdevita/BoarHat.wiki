This is an overview of the architecture to quickly understand how it works with pyglet so that 
you can integrate it with an already going project.

## Window

Subclass of pyglet.window.Window. Creates a SceneManager and contains small edits to the event system to allow 
for only an active scene's events to be called

## SceneManager

Manages scenes. Scenes are created and stored with it. The active scene is switched with it.

## Scene

Contains everything needed for a scene including the scene's batch, LayerManager, EventManager, and keyboard objects. 
Scene-wide logic is intended to live here.

## Layer

Subclass of pyglet.graphics.Group. Orders itself based on the Scene's LayerManager. Layer-wide logic is intended to live here.

Batch is automatically passed on from parent (Scene or Layer) to child (Layer, Sprite, or other object)