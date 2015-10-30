#### Hello World?

As is tradition among computer programmers, our very first program in Love2D has a very simple goal: display the text "Hello World!" to the screen. Seems simple enough, right? It turns out there are two different ways we can achieve this!

##### Create a New Project

To create a new project in Love2D, make a new folder. Using your text editor of choice, create a new file and save it in your new project folder as "main.lua".

###### Hello World - Method #1

The easy way to write our hello world program is to use the game engine to draw the text to the main game window. Add the following code to your main.lua file:

```lua
    function love.draw()
        love.graphics.print("Hello World", 400, 300)
    end
```

###### Hello World - Method #2
The slightly more difficult way to display text to the screen is to print to the 'console.' Add the following code your main.lua file:

```lua
    function love.load()
        print('Hello World!')
    end
```
The above code looks simple (and it is!), however there is a bit more we have to do before we can see the results of our work...

##### Running Your Project
###### Windows
Unless you are using a text editor that will run your Love2D project directly, the easiest way to run your project is to drag your project folder onto the Love2D icon, or to a shortcut of the icon.

![Running your project in windows](https://github.com/joelghill/SciFiGames/blob/master/Lesson%20Images/runwindows.PNG)

###### Mac OS X

Coming soon!