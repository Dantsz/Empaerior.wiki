# Basics

Empaerior has 2 types of Rectangles:

* S_Rect<T> which is a templated class with the following fields: T x,y,w,h 
* T_Rect<T> which is a templated class with the following fields: S_Rect<T> dimensions, rotation type angle

**Float_Rect_S** is a `S_Rect<Empaerior::fl_point>` and **Float_Rect** is a `Empaerior::T_Rect<Empaerior::fl_point, Empaerior::fl_point>` , they both support `EMP_GET_DATA()`.

# Functions

Theese functions are located in the Rect_Funct namespace:

* get_rect_corner (T_Rect rect, corner) - gets the position of a specified corner , it returns a [Point2](https://github.com/Darkyun991/Empaerior/wiki/Point2).Corners are located in the Rect_corners enum;

* get_rect_area(T_Rect rect) - gets the area of the rectangle