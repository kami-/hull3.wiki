Faction mapping lets you assign a default gear, uniform templates and languages to a faction. The default faction mapping can be found at [factions.h](https://github.com/kami-/hull3/blob/master/hull3/factions.h). A unit is initialized by its faction, or by the faction config entry if defined. If a faction doesn't exist in the mapping, the `Default` faction will be used, which is basically an empty gear, uniform and language.

To add/edit a faction you have to add/edit the `Factions` class hierarchy in file `hull3\factions.h`.

### Add new faction

Lets say you want to add a new faction named `HU` with gear template `AK63D`, uniform template `HU` and want your units to be able to speak Hungarian (language id `hu`) with 100% chance and English (language id `en`) with a 75% chance. Both gear and unit templates and languages need to exist!

* Open file `hull3\factions.h`.
* Add a new class named exactly like your faction, here `HU`.
* Add the `gear`, `uniform` and `languages` fields. It should look like this:

```c++
class Factions {
    ...
    class HU {
        gear = `AK63D`;
        uniform = `HU`;
        languages[] = {
            {"hu", 100},
            {"en", 75}
        };
    };
    ...
};
```
### Edit existing faction

Lets say you want to overwrite the gear template of faction `BLU_F` from `MX` to `M4`.

* Open file `hull3\factions.h`.
* Find field `gear` in the `Factions >> BLU_F` class hierarchy.
* Change the gear field to `M4`. It should look like this:

```c++
class Hull3 {
    ...
    class BLU_F {
        gear = "M4";
        uniform = "NATO";
        languages[] = {
            {"west", 100}
        };
    };
    ...
};
```

### Making changes while editing

Note that if you edit `hull3\factions.h` or any other config file while in the editor, you either have to reload the editor or resave the mission (this might not work for everyone).