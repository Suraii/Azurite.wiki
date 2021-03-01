# II - States
## What's a State
States are what you could call "scenes" in game programming. For example, the main menu of your game can be a State, the actual game (where you play) can be another state, the pause menu and the scoreboard could also be states.
### Creating States
To create a state you just have to create a class that inherit the state abstract class, named AState.
### Example
```cpp
#include <Azurite/Game.hpp> // The game mother class header
#include <Azurite/StateMachine.hpp> // The state machine header, used for anything state-related

#include <Azurite/modules/SfmlModule.hpp> // Read the module chapter for this

class MainState : public Azurite::AState { // Creating our own state
    void onStart(Azurite::Game &instance) {
        // Will be executed when the game starts
    }
    void onTick(Azurite::Game &instance) {
        // Will be executed on each game tick (100 times / second)
    }
    void onStop(Azurite::Game &instance) {
        // Will be executed when the game stops
    }
    // We'll talk about theses later
    void onPause(Azurite::Game &instance) {}
    void onResume(Azurite::Game &instance) {}
};

int main()
{
    Azurite::Game game;

    // Read the modules chapter, seriously
    std::unique_ptr<Azurite::AModule> sfml_mod(new Azurite::SfmlModule(game));

    game.addModule("sfml", std::move(sfml_mod))
    .useAsInputModule()
    .useAsAudioModule()
    .useAsAssetModule()
    .useAsDisplayModule();


    MainState state; // Creating an instance of our state 
    game.stateMachine.setState(std::make_unique<MainState>(state)); // Adding our state in the state machine

    game.run(); // This sould run our state, aka a black screen atm
}
```