Faction mapping lets you assign a default gear template to a faction. This lets you to ommit the gear template argument from the unit's initialization, which will use the gear template definded by the faction mapping.
The default faction mapping can be found at [factions.h](https://github.com/kami-/hull3/blob/master/hull3/gear/factions.h).

To add or change a faction mapping you have to edit the field `faction[]` of the `Hull3 >> Gear` class hierarchy in file `hull3\hull3.h`.

### Add new faction

Lets say you want to add a new faction named `HU` with default gear template `AK63D`.

* Open file `hull3\hull3.h`
* Find field `factions[]` in the `Hull3 >> Gear` class hierarchy.
* Append a new line in this format `{"<faction name>", "<gear template>"}`, in our case `{"HU", "AK63D"}`. It should look like this:

```c++
class Hull3 {
    ...
    class Gear {
        ...
        factions[] = {
            {"HU", "AK63D"}
        };
    };
    ...
};
```

### Overwrite gear template of default faction

The default faction mapping can be found at [factions.h](https://github.com/kami-/hull3/blob/master/hull3/gear/factions.h).

Lets say you want to overwrite the default gear template of faction `BLU_F` from `MX` to `M4`.

* Open file `hull3\hull3.h`
* Find field `factions[]` in the `Hull3 >> Gear` class hierarchy.
* Append a new line in this format `{"<faction name>", "<gear template>"}`, in our case `{"BLU_F", "M4"}`. It should look like this:

```c++
class Hull3 {
    ...
    class Gear {
        ...
        factions[] = {
            {"BLU_F", "M4"}
        };
    };
    ...
};
```

### Overwrite gear template of default faction with custom gear template

Lets say you want to overwrite the default gear template of faction `BLU_F` from `MX` to a custom template you've created called `YourCustomM16A2`. The template should be in the `hull3\gear` folder and the file should be called `YourCustomM16A2.h`. The class should be named `YourCustomM16A2` and should have the base gear classes `Rifleman` and `Vehicle` defined, it should look like this:

```c++
class YourCustomM16A2 {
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

* Open file `hull3\hull3.h`
* Include the gear template file with `#include "gear\YourCustomM16A2.h"` in the `Hull3 >> Gear` class.
* Find field `factions[]` in the `Hull3 >> Gear` class hierarchy.
* Append a new line in this format `{"<faction name>", "<gear template>"}`, in our case `{"BLU_F", "YourCustomM16A2"}`. It should look like this:

```c++
class Hull3 {
    ...
    class Gear {
        #include "gear\YourCustomM16A2.h"
        factions[] = {
            {"BLU_F", "YourCustomM16A2"}
        };
    };
    ...
};
```