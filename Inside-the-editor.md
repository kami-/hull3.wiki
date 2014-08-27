### Faction templates

Hull comes by default with the standard BI factions added into the mission SQM file.
Every faction is following the same ORBAT, 4 squads, Alpha, Bravo, Charlie and Delta.
Every single squad can be broken down into 3 fire teams and a squad leader and his medic.
To use a faction, simply remove the factions you don't wish to use.


### Unit init

The following is the init line of the CO unit.

`[this, ["CO"], ["CO", "ColorYellow"]] call hull_unit_fnc_init;`

![How it looks ingame](http://i.imgur.com/SXNk7Uc.jpg)

It will assign the gear template "CO" and create a yellow map marker with the markertext "CO", the marker will follow the unit.

`[this, ["AR"]] call hull_unit_fnc_init;`

A second example of how the template looks for unit that doesn't have a map marker.

`[this, ["Car"", "MX"]] call hull_unit_fnc_init;`

This also applies for vehicles, where instead of AR or CO, you tell hull what type of vehicle it is (Car, Armored and Truck are defaults). Arguments for vehicles are currently a subject to change. Adding gear to vehicles are currently not in hull3.



###`hull_unit_fnc_init`
Adds gear to the unit and map makers.

######Arguments
Name | Type | Required | Default value | Description
:----|:-----|:--------:|:-------------:|:-------------
`_unit` | Variable | Yes |  | The unit that will function will handle
`_gearClass` | String | Yes |  | The gear class that will be assigned to the unit
`_markerText` | String | No |  | The markertext for the unit marker, will also define the group name for the orbat
`_markerColor` | String | No |  | Defines which color the unit marker will have. For more information about the colors, read the [BI wiki](https://community.bistudio.com/wiki/setMarkerColor)

######Return
None

---

### Modules

Hull doesn't require any modules to be placed down in order to work, they are all added / activated by the addon itself.
In order to disable group markers, place down the "disable group markers" module. **Do not remove the map marker argument from the hull_unit_fnc_init as this will break the ORBAT.**
In order to disable the fire team markers, place down the "disable fire team markers" module.