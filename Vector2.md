# Basics
A vector is a allias of [Point2](https://github.com/Darkyun991/Empaerior/wiki/Point2), containing two items of the same type (*x* , *y*), that are used for certain operation like normalization.

Vector2 is a templated struct. 

Vector2f is a Vector2<Empaerior::fl_point> and supports  *EMP_GET_DATA()*.

#Operators and Methods:
## Operators
* the `+ -  += -= `operators work like basic types for adding and subtracting two vectors
* the `* / *= /=` operators work by multiplying both *x* and *y* by a one dimentional type (*like Empaerior::fl_point*)
* the `== !=` operators work exactly like they do for normal types

## Functions:
**These functions can be found in the `Empaerior::Vector2_Funct`namespace:**

* get_vector2_length(v) - for v being a Vector2<T> , it returns the length of the vector as a T
* normalize_vector2(v) - normalizes the vector v
* get_normalized() - returns a copy of the vector normalized **(Not implemented in the latest release yet)**

## Example
``` 
Empaerior::Vector2<Empaerior::fl_point> vecty = {620,49}; // Empaerior::Vector2<Empaerior::fl_point> is equivalent to 
Empaerior::Vector2f
//print the length
APP_INFO(Empaerior::Vector2_Funct::get_vector2_length(vecty));
//normalize the vector
Empaerior::Vector2_Funct::normalize_vector2(vecty);
//print the new length, which should be 1
APP_INFO( Empaerior::Vector2_Funct::get_vector2_length(vecty));```