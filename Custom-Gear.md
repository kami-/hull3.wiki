### Modifying a default gear template

For mission-specific purposes you may want to change the default gear for the sake of mission context (no radios/less ammo/different weapons etc). To do this you'll need to manually include a local copy of your custom gear file in your mission. The default load outs are available here: [Default Gear](https://github.com/kami-/hull3/tree/master/hull3/assign/gear). Chose the load out file you wish to modify from here and place it in your `hull3\` folder.

Open the file in your preferred text editor. All the gear is inherited on a class based system. This works as follows:
```c++
 class Leader : Rifleman {
```
Leader inherits the gear from Rifleman class. This means if you don't define anything in the Leader class then it will have the exact same gear as the Rifleman. This applies to each aspect of the gear, take the example below:

```c++

class MX {
class Rifleman {
weapons[] = {"arifle_MX_F", "hgun_Pistol_heavy_01_F"};
primaryAttachments[] = {"acc_flashlight"};


class Leader : Rifleman {
weapons[] = {"arifle_MX_GL_F","hgun_Pistol_heavy_01_F"};
```

Because ```primaryAttachments[] = {"acc_flashlight"};``` is defined in the base class, we don't need to call it again for the leader, it will inherit. This works well for not having to assign the same base gear to every unit or only customisng a few specific classes. It's worth noting that it doesn't do partial inheritance for example if you have ```items[] = {"ACRE_PRC343"};``` in the Rifleman base class and you add ```items[] = {"Binocular"};``` to the Leader class, it will only have the specified gear, not both items.

### Overwrite gear template of default faction with custom gear template

Lets say you want to overwrite the default gear template of faction `BLU_F` from `MX` to a custom template you've created called `delta_force`. The template should be in the `hull3\` folder and the file should be called `delta_force.h`. The class should be named `delta_force` and should have the base gear classes `Rifleman` and `Vehicle` defined, it should look like this:

```c++
class delta_force {
    ...
    class Rifleman {
        ....
    };
    ...
    class Vehicle {
        ....
    };
};
```

* Open file `hull3\hull.h`
* Include the gear template file with `#include "delta_force.h"` in the `Hull >> Gear` class.
* Find field `factions[]` in the `Hull >> Gear` class hierarchy.
* Append a new line in this format `{"<faction name>", "<gear template>"}`, in our case `{"BLU_F", "delta_force"}`. It should look like this:

```c++
class Hull3 {
    ...
    class Gear {
        #include "delta_force.h"
        factions[] = {
            {"BLU_F", "delta_force"}
        };
    };
    ...
};
```

### Making changes while editing

Please make note that if you edit `hull3\hull3.h` while in the editor map overview, you need to reload the editor by going back to the main menu and selecting Editor again for the changes to take effect. Arma initializes some hull files before you actively preview the mission.