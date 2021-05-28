Getting started with GameTools is a fairly simple process

## Requirements

requirements
```
- pygame
- python 3.7 or higher but 3.8 is recommended.
- An understanding of python to the moderate level.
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

## A Basic Project Setup

```python
#./MyProject/Main.py
import GameTools
from GameTools import Templates, Entity, Tools
from Templates import ProjectTemplates

# Class Inheritance! Its pretty cool if you dont know what it is already
class myGame(ProjectTemplates.Pygame): 
    def start(self):
        self.box = Entity.Entity(Math.plane(0,0,200,200))
        GameTools.Tools.Messaging.send_Message("Default Message",None,TestKwarg='coolTest') #args and Kwargs are passed into a recved message.

    # dt is deltatime in seconds with decimal precision.
    def update(self, dt): 
        self.box.move(Math.point(50*dt,0))
        if self.box.plane.x+self.box.plane.w-10>=self.width:
            self.box.plane.x=0
    
    def draw(self):
        pygame.draw.rect(self.window,(0,0,0),self.box.plane.export())

myGame(600,600,"My Game")
```