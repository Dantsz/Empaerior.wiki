# Basics
The event listener is a class that calls provided function when an Empaerior::Event is called.
## The Empaerior Event
The Emaperior::Event is a wrapper around SDL_Event which can be marked as handled and ignored if during an Handling_Event call, as each event is shared by all listeners by reference, so marking the event as handled by one listener would stop it from being used by the others.

For that pourpose, the event listener can be interacted from 2 functions:
* event_handled(Empaerior::Event& event) - which marks an event as handled
* Empaerior::boole is_event_handled - to check the state of the event
 
These functions should be used in an EventCallback to check if the event has been handled or to handle it

## Methods and classes
* EventCallback - is a std::function that takes as an argument an Empaerior::Event in case it might need to get more information out of it (i.e keyboard events)

The Event_Listener has 2 function:
* register_event(Empaerior::u_inter type, EventCallback callback, Empaerior::s_inter times) - adds the callback and ties it to the specified event type and will be called *times* times
* handle_Events(const SDL_Event& cur_event) - executes the callbacks of the type of sdl_event provided

Event-related functions:
These function can be used in the callbacks

* is_event_handled(const Empaerior::Event& event) - returns 1 if the event has been handled by another callback from any listener and returns 0 if it hasn't been handled

* event_handled(Empaerior::Event& event) - marks the event as handled 