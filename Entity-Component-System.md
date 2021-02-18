# Introduction
My implementation of ECS is heavily based on Austin Morlan's, which can be found [here](https://austinmorlan.com/posts/entity_component_system/#introduction)(I suggest reading this to get an idea of how it works), although, mine has more functionality and ease of use.

# How it works
The Empaerior::Ecs class contains all the data used together with the methods to interact with the entities, components and systems
The entity struct has just an int, id.
The majority of methods were an entity is necessary take an unit64_t(the id of the entity) and not a reference to  an object entity.
Systems are classes that have methods and a list of entities whose components can be modified by the system. The list contains all the entities that have 
meet all the criteria(have all the components) of the system.
#Concepts
systemT = This represents a system. Any class/struct that has a pointer to an `Empaerior::EntityList`, any type of pointer *should* do , but I recommend std::shared_ptr.`Empaerior::EntityList` contains a vector of the Entity IDs.

# Functions
It has the following functions
* Init() - Initializes the ecs.

* create_entity_ID() - returns the next free id , this function should be used when creating a new entity

* destroy_entity(int id) - destroy the entity with id *id*, clears any components the entity was associated with 

* get_entity_signature(int id) - return a vector of bools that represents the components of the entity

* register_system<systemT system>(systemT& your_system_here) - initializes the system provided by the single parameter 

* register_component <template component class/classes> - makes the ecs aware of a component, so the systems can work with it

* add_component <template component class> (int id , component) - add the component to the entity, if the component class is not registered, register it
* remove component <template component class/classes> (int id) - removes the component of the entity
* get_component<component> (int id) - returns a reference to the component
* get_component_id <template component class> - returns the id of a component
* get_system_signature <template component class> - returns the signature of a system (a vector of bools)

* set_criteria_for_iteration<systemT system, template system class/classes> - set what components the entity must have for the system to be iterated over
* add_criteria_for_iteration<systemT system, template system class/classes> - entity must have the component specified in order for the system to be iterated over

* has_components<template component class/classes> (int id) - takes a list of components and returns 1 if the entity has all of them or 0 otherwise

# Example
```
#include <iostream>
#include "core/ecs/ECS.h"

struct position
{
	float x, y;
};

struct angle
{
	float angle;
};

class Position_System 
{
public:
	void print_positions(Empaerior::ECS& ecs)
	{
		
		for (auto& entity : entityList->m_entities)
		{
			std::cout << ecs.get_component<position>(entity).x << ' ' << ecs.get_component<position>(entity).y << '\n';
		}

	}
public:
std::shared_ptr<Empaerior::EntityList> entityList;

};





int main()
{
	//creating an ecs
	Empaerior::ECS ecs;
	ecs.Init();
	//registering components
	ecs.register_component<position,angle>();

	//creating  a system
	Position_System THEsystem;
        ecs.register_system<Position_System>(THEsystem);
	//registering the components the entity must have 
	ecs.set_criteria_for_iteration<Position_System , position, angle>();

	for (uint64_t i = 0; i < 1000000ULL; i++)
	{
		auto entity = ecs.create_entity_ID();
		ecs.add_component<position>(entity, {});
	}


	system.print_positions(ecs);

	
	return 0;
}

```

# Components & Systems
The engine comes out of the box with some components and system, nothing stops you from making your own, but these might prove to be a short path into using the Ecs
* [Sprite_System]()
* [Event_Listener]()
* [T_E_System]()
