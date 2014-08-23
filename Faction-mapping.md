Faction mapping lets you assign a default gear template to a faction. This lets you to ommit the gear template argument from the unit's initialization, which will use the gear template definded by the faction mapping.
The default faction mapping can be found at [factions.h](https://github.com/kami-/hull/blob/master/hull/gear/factions.h).

To add or change a faction mapping you have to edit the field `faction[]` of the `Hull >> Gear` class hierarchy in file `hull\hull.h`.

### Add new faction

Lets say you want to add a new faction named `HU` with default gear template `AK67D`.

* Open file `hull\hull.h`
* Find field `factions[]` in the `Hull >> Gear` class hierarchy.
* Append a new line in this format `{"<faction name>", "<gear template>"}`, in our case `{"HU", "AK67D"}`. It should look like this:

```c++
class Hull {
    ...
    class Gear {
        ...
        factions[] = {
            {"HU", "AK67D"}
        };
    };
    ...
};
```

### Overwrite gear template of default faction

The default faction mapping can be found at [factions.h](https://github.com/kami-/hull/blob/master/hull/gear/factions.h).

Lets say you want to overwrite the default gear template of faction `USMC` from `M4SOC` to `M4`.

* Open file `hull\hull.h`
* Find field `factions[]` in the `Hull >> Gear` class hierarchy.
* Append a new line in this format `{"<faction name>", "<gear template>"}`, in our case `{"USMC", "M4"}`. It should look like this:

```c++
class Hull {
    ...
    class Gear {
        ...
        factions[] = {
            {"BLU_F", "MX"}
        };
    };
    ...
};
```

### Overwrite gear template of default faction with custom loadout

Lets say you want to give a faction a geartemplate that you have made yourself.

* Open file `hull\hull.h`
* Find field `factions[]` in the `Hull >> Gear` class hierarchy.
* Add your template to the `Hull >> Gear` by including your class

```c++
class Hull {
    ...
    class Gear {
        #include "YourCustomM16A2.h"
        factions[] = {
            {"BLU_F", "YourCustomM16A2"}
        };
    };
    ...
};
```