## Making your own effect:

Creating your own led effects is super easy.
You only need to create a class, add your logic to make the animation, 
include it in the EffectsLoader, register it and increase the number of effects.

I will show you how to create a new animation with an example.
We are going to create an Animation that sets the 50th led (in the array) to the currently selected color.\
Just keeping it simple :)
I will name this SingleLed.

(names for Class can be changed as you like)

First you create a .h file, in my example I will name this file singleLed.h
You then place it inside the src/effects folder like this:
![](https://github.com/MarvinBeym/3D-Printer_Enclosure-Controller_ESP32/blob/master/Images/effects%20example/making%20the%20.h%20file.jpg)

Now open the file and create the file like shown below:
(ignore errors, this is because files like FasLED.h are not included, including them is not needed usually)
```c
class SingleLed: public Effect{
    public:
        SingleLed(const char* name){
            setName(name);
        }
        void HandleEffect(CRGB* leds, int numberOfLeds, int color, int* additionalValues){
            leds[50] = color;
            FastLED.show();
        }
};
```
Inside HandleEffect you can now programm your effect
As you can see in the example leds is your fastled array, numberOfLeds is the total amount of leds available.
color is the currently selected color,
int* additionalValues is an array of int values.
This array get passed inside the main.cpp file. If you need more values from the main code, you need to add it to this array inside the main.cpp.

You can see im just setting led at the index 50 to the currently selected color
and then calling FastLED.show() to show the animation.


Now the last thing to do is include your .h file inside the EffectsLoader, increase the number of effects and register it.
![](https://github.com/MarvinBeym/3D-Printer_Enclosure-Controller_ESP32/blob/master/Images/effects%20example/register%20new%20effect.jpg)


After you upload the changed code to your esp32 you should be able to select it both on the display and on the webinterface.
