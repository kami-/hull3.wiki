### Faction templates

Hull comes by defualt with the standard BI factions added into the mission SQM file.
Every faction is following the same ORBAT, 4 squads, Alpha, Bravo, Charlie and Delta.
Every single squad can be broken down into 3 fire teams and a squad leader and his medic.
To use a faction, simply remove the factions you dont wish to use.


### Unit init

The following is the init line of the CO unit.

`[this, ["CO"], ["CO", "ColorYellow"]] call hull_unit_fnc_init;`

![How it looks ingame](http://i.imgur.com/SXNk7Uc.jpg)

It will assign the gear template "CO" and create a yellow map marker with the markertext "CO", the marker will follow the unit.

`[this, ["AR"]] call hull_unit_fnc_init;`

A second example of how the template looks for unit that doesnt have a map marker.

`[this, ["Car"", "MX"]] call hull_unit_fnc_init;`

This also applies for vehicles, where instead of AR or CO, you tell hull what type of vehicle it is (Car, Armored and Truck are defualts). Arguments for vehicles are currently a subject to change. Adding gear to vehicles are currently not in hull3.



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



The  hull_unit_fnc_init works in the following way;
First argument (this) can not be changed, since it refers to the unit, second argument is "CO" which refers to the gear class that should be assigned to the unit. The third argument is markertext for the map marker which will be displayed on the units position. Fourth and the last argument is ColorYellow, this defines which color the mapmarker will have. For more information about colors,