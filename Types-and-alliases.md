# Aliases
Used in order to maintain consistency and to make changing stuff easier across the engine:
### The engine uses the following aliases:
Basic types:
* Empaerior::byte - 8-bit unsigned integer
* Empaerior::u_int - 32-bit unsigned integer
* Empaerior::s_int - 32-bit signed integer
* Empaerior::u_inter - 64-bit unsinged integer
* Empaerior::s_inter - 64-bit signed integer
* Empaerior::boole - bool type
* Empaerior::ch - character
* Empaerior::fl_point - floating point value

Types:
* Empaerior::v_pair - an pair of two values (at the moment just a wrapper around std::pair with no plans to change it )
* Empaerior::string - a string of characters (at the moment just a wrapper around std::string with no plans to change it )
* Empaerior::vector - std::vector
[Rectangles](https://github.com/Darkyun991/Empaerior/wiki/Rect)
* Empaerior::Int_Rect - a basic rectangle, with the origin at the upper left, made of integers (x,y,w,h)
* Empaerior::Float_Rect_S - a basic rectangle, with the origin at the upper left, made of Empaerior::fl_point (x,y,w,h)
* Empaerior::Float_Rect- a *Empaerior::Float_Rect* with rotation , the dimensions of the rect are kept in the Empaerior::Float_Rect_S *dimensions* and the rotation in the Empaerior::fl_point *angle* (which is represented in degrees)

* [Empaerior::Vector2](https://github.com/Darkyun991/Empaerior/wiki/Vector2)
* Empaerior::Vector2f - a vector of Empaerior::fl_points
* Empaerior::Color - a allias for SDL_Color
* [Empaerior::Sprite](https://github.com/Darkyun991/Empaerior/wiki/Graphic-elements#empaeriorsprite)
* [Empaerior::Text_Sprite](https://github.com/Darkyun991/Empaerior/wiki/Graphic-elements#empaeriortext_sprite)

