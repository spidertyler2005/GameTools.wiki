# GameTools.Templates.ProjectTemplates
This contains a few templates for full projects.

# Classes
```python
GameTools.Templates.ProjectTemplates.Game
GameTools.Templates.ProjectTemplates.Pygame
```

## Game
This is a template!, edit everything as much as you like!
### Methods
```python
__init__(self, width, height, title, AnnounceStart = True) -> creates some basic variables
start(self) -> (EMPTY METHOD) code that runs on the start of the game
draw(self) -> (EMPTY METHOD) runs every "frame"
update(self, dt) -> (EMPTY METHOD) runs every "frame"
events(self, dt) -> (EMPTY METHOD) handles events
start_GameLoop(self) -> creates the gameloop
draw_Entity(self,Entity) -> runs draw method on your entity while passing in the self.window variable
```

## Pygame(Game)
This inherits the Game Template.
### Methods
```python
__init__(self,width,height,title, frameRate = 60, fillColor = (255,255,255), AnnounceStart = True) -> creates some basic variables
start(self) -> (EMPTY METHOD) code that runs on the start of the game
draw(self) -> (EMPTY METHOD) runs every "frame"
update(self, dt) -> (EMPTY METHOD) runs every "frame"
events(self, dt) -> (EMPTY METHOD) handles events
start_GameLoop(self) -> creates the gameloop
draw_Entity(self,Entity) -> runs draw method on your entity while passing in the self.window variable
```