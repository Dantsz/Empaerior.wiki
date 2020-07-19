# Functions
##### The function are part of the ```Empaerior::Input::Keyboard``` namespace

You can find the scancodes and keycodes [here](https://wiki.libsdl.org/SDL_Keycode?highlight=%28%5CbCategoryEnum%5Cb%29%7C%28CategoryKeyboard%29https://wiki.libsdl.org/SDL_Keycode?highlight=%28%5CbCategoryEnum%5Cb%29%7C%28CategoryKeyboard%29) and [why there are two functions that basically do the same thing here](https://wiki.libsdl.org/CategoryKeyboard)

* is_key_pressed(const SDL_Scancode& key) - returns true if the key is pressed else false
* is_physical_key_pressed(const SDL_Keycode& key) - returns true if the key is pressed else false 