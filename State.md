# Basics
A State of the engine, it contains an *Empaerior::ECS* and a camera. Each State should be contained in the application's vector(*states*).
The Empaerior::State class is meant to be inherited from in order to create different states.

## Methods
The base Empaerior::State class has the following pure-virtual methods, to be defined in the children classes, you don't have to use them , but are there as the state should have them:
 * virtual void Update(const unsinged int& dt)
 * virtual void Render()
 * virtual void handleevents(const SDL_Event& event)/s

The base Empaerior::State class also has the following methods:
 * void set_camera(const Empaerior::Rect& rect) - sets the camera to the specified rect		
 * Empaerior::Camera& get_camera() - return the camera