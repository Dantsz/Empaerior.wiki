# Basics
The application class is the main entry in the engine, it has a window and a vector of [States](https://github.com/Darkyun991/Empaerior/wiki/State).It is also responsible for handling how the application runs and what does it do while running.It is designed to be a singleton which manages static variables and be modified by the user through polymorphism, inheriting from it ,overloading and adding function or other variables.
The Empaerior::Application class is intended to be inherited from in order to create custom applications

*In order for the engine to use a used-defined application, define the Create_Application function (_Application* Create_Application()_) to dynamically allocate a instance of the used-defined class

* You have absolute freedom when working with the child class.

* The only major thing you need to take care of is to overload the run functions.(i.e implementing a game loop or just an event-based thingy)(the _Application_ project contains a template for an Application with a game loop)

* The _run_ function is the only function executed in the entry point (_main.h_) that that is intended to be changed

##  State-related functions

The default Empaerior::Application holds the states in a container (*states*) and has another container (*active_states*) which contains indexes to states marked as active. When handling events/updating/rendering , the application will interate only on the states present in the *active_states*.

### State Creation/Deletion/Activation/Pausing

* Empaerior::s_int push_state (State* state) - adds the *state* to the application's container *does not activate the state)* , returns the index of the state in the container

* activate_state (Empaerior::s_inter index) - activates the state

* pause_state(Empaerior::s_inter index) - removes the state from the *active_states* container and will no longer be  iterated over.

*delete_state (Empaerior::s_inter index) - [WIP]

### Active State Manipulation

These functions change the order in which the states are being updated.

* move_up_by(Empaerior::s_inter index , Empaerior::s_inter n) - moves the state up making it to be updated in front of the following n states

* move_below_by(Empaerior::s_inter index , Empaerior::s_inter n) - moves the state up making it to be updated behind the previous n states

* move_top(Empaerior::s_inter index) - moves the state to the top which makes it the first state updated

* move_bottom(Empaerior::s_inter index)  - moves the state to the bottom which makes it the last state updated