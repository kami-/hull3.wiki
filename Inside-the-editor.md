Hull comes by defualt with the standard BI factions added into the SQM.
Every faction is following the same ORBAT, 4 squads, Alpha, Bravo, Charlie and Delta. Every single squad can be broken down into 3 fire teams. Every single group / fireteam are defined in hull. This is not done on a file level, whereas you would be forced to update a file to add the new group, they are instead defined through a function call. For an example of how the group is defined, here is how the CO is defined

`[this, ["CO"], ["CO", "ColorYellow"]] call hull_unit_fnc_init;`

First argument (this) can not be changed, since it refers to the unit, second argument is "CO" which refers to the gear class that should be assigned to the unit. The third argument is markertext for the map marker which will be displayed on the units position. Fourth and the last argument is ColorYellow, this defines which color the mapmarker will have. For more information about colors, [BI wiki](https://community.bistudio.com/wiki/setMarkerColor)


