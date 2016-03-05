Full guide and examples.

## Game

### Creating a Game

1. Start by including <Reis.h> into your main .cpp file.

    ![Include](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/window1.png)

2. Create a new Game application.  

    ![New Game](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/window2.png)  

    >game.**create**(*...*) receives your game title and window size.  

3. Create a list of all game Scenes (mandatory).  

    ![Prepare Scenes](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/window3.png)

    >In your game, Scenes will work like game states.  
These states will tell you where you are in your game: loading screen, menu, first stage, last stage, etc.  
You will be switching states over the course of the game.  
We will get back to that at [Chapter 2: Scene](#scenes).  

4. Start your Game.

    ![Run Game](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/window4.png)

    >When you quit your game (by any means), the application will finish and send you straight to game.**end**().  
This method will clean up any remaining Scenes and terminate SDL.

## Scenes

Add explanation here.

### Creating a Scene

1. Create class

2. Add to main .cpp file.

### Changing Game States/Scenes

(image)

### Using Transitions

(image)

## Graphics

### Graphics: Shapes

(image)

### Graphics: Text

(image)

## Input

### Using Keyboard input

(image)

### Using Mouse input

(image)

### Using Controller input

(image)