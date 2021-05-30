# GameTools.Templates.ProjectTemplates
This contains a few templates for full projects.

# Classes
```python
GameTools.Templates.FullTemplate.game
```

## game(ProjectTemplates.Pygame)
This inherits the Pygame Template.
### Methods
```python
__init__(self,width,height,title, frameRate = 60, fillColor = (255,255,255)) -> creates some basic variables
start_GameLoop(self) -> creates the gameloop
draw_Entity(self,Entity) -> runs draw method on your entity while passing in the self.window variable
placeHolder(self,dt=0) -> PlaceHolder for methods that arent defined.
```

---

# Methods

## createGame(w,h,title,frameRate=60,fillColor=(255,255,255))
```python
return FullTemplate.game(w,h,title, frameRate=frameRate , fillColor=fillColor)
```

---

# Decorators

All of these decorators essentially do the same thing. They all take your game object and set the different methods.

## events(gameObject)

## draw(gameObject)

## update(gameObject)

## start(gameObject)