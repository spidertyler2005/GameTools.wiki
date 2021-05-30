Getting started with GameTools is a fairly simple process

## Requirements

requirements
```
- pygame
- python 3.7 or higher but 3.8 is recommended.
- An understanding of python to the moderate level.
- An understanding of the basics of pygame.
```

To install pygame run `python3 -m pip install pygame` in your terminal

To make sure everything is done correctly run the following code in IDLE
```python
>>> import GameTools
>>> GameTools.Templates.ProjectTemplates.Pygame(200,200,"Test")

pygame 2.0.1 (SDL 2.0.14, Python 3.8.5)
Hello from the pygame community. https://www.pygame.org/contribute.html

Thank you for using GameTools.
This tool is completely free so consider donating!
      
version: 0.1.x
Published by: Benjamin Austin
```

---

## A Basic Project Setup

```python
#./MyProject/Main.py
import GameTools, time, pygame
from GameTools.Templates import ProjectTemplates
from GameTools import Templates, Entity, Tools
from GameTools.Tools import Math
from Templates import ProjectTemplates

class myGame(ProjectTemplates.Pygame): 
    def start(self):
        self.box = Entity.Entity(Math.plane(0,0,Math.calculate_Coords(206,game),Math.calculate_Coords(206,game)))
        GameTools.Tools.Messaging.send_Message("Default Message",None,TestKwarg='coolTest')
        self.direction = 1
    
    def events(dt):
        for event in pygame.event.get():
            pass

    def update(self, dt): 
        box.move(Math.point(0.2*dt*game.direction,0))
        if self.box.touching_X(1):
            self.direction=-1
        if self.box.touching_X(0):
            self.direction=1
    
    def draw(self):
        self.draw_Entity(self.box)

myGame(720,512,,"My Game")
```

## Another Way To Write Your Projects
```python
#./MyProject/Main.py
import GameTools, time, pygame
from GameTools.Templates import ProjectTemplates
from GameTools import Templates, Entity, Tools
from GameTools.Tools import Math
from GameTools.Templates import FullTemplate

game = FullTemplate.createGame(720,512,"My Game",frameRate=60)
box = Entity.shapes.rectangle(Math.plane(0,0,Math.calculate_Coords(206,game),Math.calculate_Coords(206,game)),(0,0,0))
game.direction = 1

@FullTemplate.start(game)
def start():
    GameTools.Tools.Messaging.send_Message("Default Message",None,TestKwarg='coolTest')

@FullTemplate.events(game)
def events(dt):
    for event in pygame.event.get():
        pass

@FullTemplate.update(game)
def update(dt):
    box.move(Math.point(0.2*dt*game.direction,0))
    if box.touching_X(1):
        game.direction=-1
    if box.touching_X(0):
        game.direction=1

@FullTemplate.draw(game)
def draw():
    game.draw_Entity(box)

game.start_GameLoop()
```