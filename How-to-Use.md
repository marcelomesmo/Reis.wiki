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
We will get back to that in the [next section](#creating-a-scene).  

4. Start your Game.

    ![Run Game](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/window4.png)

    >When you quit your game (by any means), the application will finish and send you straight to game.**end**().  
This method will clean up any remaining Scenes and terminate SDL.

### Creating a Scene

Add explanation here.

A Game works much like a Theater: it contains a bunch of Scenes where the action rolls, the characters develop and the history is told, and we keep on changing those scenes until the grand finale.  
  
In Digital Games, we usually have a set of common scenes: a loading screen, a splash screen (to display our company logo), a menu screen (to select our options and start our gameplay), a pause screen, etc etc. Between those, we add a lot of stage screens, cinematics, character menus and many others.  
They are pretty much important you know. They run around everything.  

    ![Game is like a Theater](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/scene1.png)  

Scenes make your game flow. They work like a state machine: you move from one state to another based on a condition that makes the transition between the scenes.  

    ![State Machine](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/scene2.png)
  
Let's starting learning how to make a Game Scene:

1. First things first. Create a new class. Here we'll call it **IntroScene**.

    >We will be creating a .h and .cpp file for every class, unless told otherwise. It is a good practice in C++ to put all our *definitions* inside the .h file and all our *implementations* inside the .cpp file.

    ![Creating a new Scene](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/scene3.png)

Our IntroScene class will be a *Scene*. If you are not familiar with inheritance, check: [C++ Inheritance](http://www.cplusplus.com/doc/tutorial/inheritance/).

    >Some points:
It is also a good practice in C++ to keep track of our #ifndef - #endif and #define, this is a preprocessor technique to prevent a header file for being included multiple times.
Don't forget to include <Reis.h>. We need it to locate our Scene class.  

2. Now we need to make ourselves a skeleton Scene.

    ![Creating a new Scene](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/scene4.png)

I will be breaking this up for you.

3. First we add all the methods inherited from Scene.

    ![Creating a new Scene](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/scene5.png)

    >All Scenes work like this:
At beginning of the scene we call the *init* method, to start objects, variables, etc.
We them *update* that scene every computer cycle.
We *render* stuff on screen.
We can of course, *pause* and *resume* our scene.
And when we are done, we *end* our scene. Cleaning up everything we left behind.

Notice that every scene must have a unique ID, we will set that on *getID*.

4. We also need to create a singleton for our Scene.
 
    ![Creating a new Scene](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/scene6.png)

    ![Creating a new Scene](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/scene7.png)

Imagine that as our Scene object. That will be required for our Game to manipulate Scene transitions. You shouldn't be using it, so you can just ignore for now.

5. Finally, go back to our main class file and add our Scene to the game.  



### Changing Game States/Scenes
  
(image)

### Using Transitions

Imagine that moment when the lights turn off, the actors move out, the curtain is down and the background is changed. That, my friend, is a Scene transition.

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