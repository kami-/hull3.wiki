For some missions you might want to set a very specific time or weather setting, you can override the default Hull3 settings with the following method.

## Hull.h

In the ```hull3\hull.h``` file simple add the following code and modify it to the values required. Defaults can be found [here](https://github.com/kami-/hull3/blob/b951cfaea38be0c624eb7ead6035da8593c242ff/hull3/mission_params.h). In the following example we've changed ```Dawn``` to be 3:30am rather than the default 4:50am.

```c++
class MissionParams {
    // Time HH24:mm
    time[] = {
        {3, 30}, // Dawn
        {5, 50}, // Early Morning
        {9, 0}, // Morning
        {12, 0}, // Noon
        {15, 0}, // Afternoon
        {17, 50}, // Evening
        {18, 50}, // Dusk
        {0, 0} // Night
    };
};
```

## Description.ext
If you've set specific weather values you will also want to make sure that the ```description.ext``` selects these by default. You can see the default values [here](https://github.com/kami-/hull3/blob/master/hull3.Altis/description.ext).