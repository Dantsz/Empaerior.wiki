# Basics
Timers are object that count the time. These are found in *Timer.h* :

* SDL_Timer - a timer that uses sdl to keep track of the time (it's most probably going to be deprecated)
* Timer - a timer that uses c++ library functions

***The difference between them is that *Timer* doesn't have the ability to be paused and can return the time in several formats (milliseconds, second , nanoseconds,etc.) and types (fl_point,u_inter,double,etc) , while `SDL_Timer` only returns  millisecond in u_int***

# SDL_Timer
`Empaerior::SDL_Timer`
## Methods
It has the following methods:
* start() - starts the timer
* stop() - resets the timer
* pause() - pauses the timer
* unpause() - unpauses the timer after it has been paused
* getTicks() - returns an `u_int` representing the time in milliseconds the timer has been active (started&unpaused)
* isStarted() - returns true if the timer has been starter, otherwise it returns false
* isPaused() - returns true if the timer has been paused, otherwise it returns false\
## Example
```
void time_function(){

Empaerior::SDL_Timer timy;
timy.start() // start
//code to time//
timy.pause();
//code not timed//

std::cout<< timy.getTicks(); // get the time

}
```
# Timer
`Empaerior::Timer`
## Methods

*start() - starts the timer
*stops() - stops the timer from counting

*getTicks() - returns the time counted (if the timer has not been stopped it returns the time between start and this function call,or if it was stopped , it returns the time between `start()` and `stop()` function calls).By default, the function returns the time in milliseconds as an `u_inter` , in order to be compatible with `SDL_Timer`, but this can be changed by using the function with a the type to be returned and the `std::chrono *Convenience Typedefs*` (std::chrono::second, std::chrono::millisecond) *(see example)*
## Examples
```
Empaerior::Timer timy;
timy.start();//starts the timer
//some code to time//
timy.stop(); //stop the timer

Empaerior::u_inter integral_ms = timy.getTicks();//Returns the time in millisecond as u_inter
std::cout << "The code took about " << integral_ms << " ms to run\n";
double double_s = timy.getTicks<double,std::chrono::seconds>();//Returns time in seconds as double
std::cout<< "The code took" << double_s << " s to run\n";

```