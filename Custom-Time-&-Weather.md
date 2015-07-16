For some missions you might want to set a very specific time or weather setting, you can override the default Hull3 settings with the following method.

## Hull.h

In the ```hull3\hull.h``` file simple add the following code and modify it to the values required. Defaults can be found [here](https://github.com/kami-/hull3/blob/b951cfaea38be0c624eb7ead6035da8593c242ff/hull3/mission_params.h).

BLUFOR and OPFOR sharing same frequencies:
```c++
class MissionParams {
    // Date YYYY-MM-DD
    date[] = {
        {2035, 6, 1}, // New Moon
        {2035, 6, 12} // Full Moon
    };

    // Time HH24:mm
    time[] = {
        {4, 50}, // Dawn
        {5, 50}, // Early Morning
        {9, 0}, // Morning
        {12, 0}, // Noon
        {15, 0}, // Afternoon
        {17, 50}, // Evening
        {18, 50}, // Dusk
        {0, 0} // Night
    };

    // Fog Strength, Decay, Base
    fog[] = {
        {0,     0,      0}, // Light
        {0.2,   0,      0}, // Medium
        {0.4,   0,      0} // Heavy
    };

    // Overcast, Rain, Rainbow, Lightnings, Wind Strength, Wind Gusts, Waves, Humidity
    weather[] = {
        {-1}, // Random
        {0,     0,      0,      0,      0,      0,      0,      0}, // Clear (Calm)
        {0.01,  0,      0,      0,      0.25,   0.5,    0.25,   0.2}, // Clear (Light Winds)
        {0.01,  0,      0,      0,      0.50,   0.75,   0.75,   0.2}, // Clear (Stong Winds)
        {0.48,  0,      0,      0,      0,      0,      0.1,    0.2}, // Overcast (Calm)
        {0.48,  0,      0,      0,      0.25,   0.5,    0.25,   0.2}, // Overcast (Light Winds)
        {0.48,  0,      0,      0,      0.50,   0.75,   0.75,   0.2}, // Overcast (Strong Winds)
        {1,     1,      0,      0,      0.25,   0.5,    0.75,   0.9}, // Rain (Light Winds)
        {1,     1,      0,      0,      0.50,   0.75,   0.75,   0.9}, // Rain (Strong Winds)
        {1,     1,      0,      1,      0.75,     1,      1,      1}, // Storm
    };
};
```

## Description.ext
If you've set specific weather values you will also want to make sure that the ```description.ext``` selects these by default. You can see the default values [here](https://github.com/kami-/hull3/blob/master/hull3.Altis/description.ext).