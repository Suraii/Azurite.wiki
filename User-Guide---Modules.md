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