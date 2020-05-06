## Now you will learn to set up the Engine and make your first game window.

To use the features of the ThreeDEngine, you must import it. Copy the ThreeDEngine Folder to your project folder before importing it.

```py
import ThreeDEngine as tde
```

Try running the code now to see if you get any errors while importing. If you do not get any errors, then you can continue.

Now you have to make the class with the main game loop. We have to make sure that you inherit from the App class.

```py
from ThreeDEngine.app import App

class Game(App):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Make sure you declare any class variables before the super().__init__() function

    def update(self, dt):
        # any code for your game logic
        pass

    def render(self):
        # any code for rendering objects
        pass
```

Now we have to initialize the Game class to start our game. The first two arguments are the window size and the third argument is the window's title.
```py
if __name__ == "__main__":
   game = Game(1024, 720, "My first 3D game")
```

Congrats! You just made your first window with the ThreeDEngine.