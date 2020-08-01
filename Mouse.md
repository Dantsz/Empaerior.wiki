# Functions
#### These functions are contained in the ```Empaerior::Input::Mouse``` namespace.

* get_screen_mouse_coords(const Empaerior::VK_RendererGraphicsInfo&(renderer settings)) - returns a Point2f which contains the coordinates of the mouse relative to the window
* get_world_mouse_coords(const Empaerior::VK_RendererGraphicsInfo&(renderer settings) ,const Empaerior::Camera2D& camera) - returns a Point2f which contains the coordinates of the mouse relative to the camera
* show_cursor(bool) - I guess it's evident