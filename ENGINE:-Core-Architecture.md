### Warning
_This part only deals with the engine's **INNER** architecture. You don't need to read this to understand how to properly use it. Note that it can still be interesting !_

# ENGINE's CORE
Engine's global class architecture

![alternative text](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/Suraii/Azurite/documentation/documentation/engine_core_architecture.md)

Each instance of **Game** should represent one game. Each **Game** class will construct one **StateMachine**, one **ComponentStorage**, and one **SystemManager**, and destruct them as well when needed.

# STATE MACHINE
The States manager class

![alternative text](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/Suraii/Azurite/documentation/documentation/engine_state_machine.md)



# COMPONENTS STORAGE
The generic data container

![alternative text](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/Suraii/Azurite/documentation/documentation/engine_components_storage.md)

# SYSTEMS MANAGER
The game logic functions manager

![alternative text](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/Suraii/Azurite/documentation/documentation/engine_systems_manager.md)

# MODULES
Plugins to use external features in the program

![alternative text](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/Suraii/Azurite/documentation/documentation/engine_modules.md)
