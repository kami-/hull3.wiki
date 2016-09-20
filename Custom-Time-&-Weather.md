For some missions you might want to set a very specific time or weather setting, you can override the default Hull3 settings with the following method. The below example outlines how to change the time but the same method can be used to adjust the weather.

## Hull.h

In the ```hull3\hull.h``` file simply add the following code and modify it to the values required. Defaults can be found [here](https://github.com/kami-/hull3/blob/b951cfaea38be0c624eb7ead6035da8593c242ff/hull3/mission_params.h). In the following example we've changed ```Dawn``` to be 3:30am rather than the default 4:50am.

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
If you've set specific time/weather values you will also want to make sure that the ```description.ext``` selects these by default. You can see the default file [here](https://github.com/kami-/hull3/blob/master/hull3.Altis/description.ext). In the following example we've set 
```c++ 
default = 0;
``` 
which means Dawn is the default parameter that is selected as it's the first in the array.

```c++
    class Hull3_TimeOfDay {
        title = "Time of Day";
        values[] = {0,1,2,3,4,5,6,7};
        texts[] = {"Dawn", "Early Morning", "Morning", "Noon", "Afternoon", "Evening", "Dusk", "Night"};
        default = 0;
        code = "hull3_mission_timeOfDay = %1";
    };
```