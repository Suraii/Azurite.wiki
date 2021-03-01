# Azurite Engine User Guide

### What is Azurite ?
Azurite is a small project inspired by another game engine named Amethyst (https://amethyst.rs/)
It aims to be a **low-level** **ECS** C++ game engine library.

### Why should I use Azurite ?
- Azurite can help you make small games quickly while being very light-weighted.
- Every single part of the Engine is fully customizable, allowing you to implement anything you need.
- Since it's a low level engine, it can help you understand how ECS game engines works.

## I - Modules
### What's a module ?
Let's start with the basics.

Modules are part of the game that allows it to communicate with its environment (keyboard, screen, speakers, ...).
### Placeholders
Modules can be anything, but the Game specify 4 main types of modules called placeholders :

- The Display Module, used to draw sprites
- The Input Module, used to fetch inputs
- The Audio Module, used to play sounds
- The Asset Module, used to load files

_These placeholders aren't mandatory if you don't need all these features_
### Built-in Modules
At this moment there is one built-in module named SfmlModule, it can be used as any of the 4 placeholders.
### Example
```cpp
#include <Azurite/Game.hpp> // Azurite motherclass
#include <Azurite/modules/SfmlModule.hpp> // The built-in Sfml module

int main() {
    Azurite::Game game; // Creating a game object, the first step of any Azurite project
    
    std::unique_ptr<Azurite::AModule> sfml_mod(new Azurite::SfmlModule(game)); // Creating an instance of the Sfml module

    game.addModule("sfml", std::move(sfml_mod)) // Adding the module to our game
    .useAsInputModule() // Specify that we want to use this module as the default Input module
    .useAsAudioModule() // ... Audio module
    .useAsAssetModule() // ... Asset module
    .useAsDisplayModule(); // ... Display module
 
}
```