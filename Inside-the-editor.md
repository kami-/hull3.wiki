### Faction templates

Hull comes by default with the standard BI factions added into the mission SQM file.
Every faction is following the same ORBAT, 4 squads, Alpha, Bravo, Charlie and Delta.
Every single squad can be broken down into 3 fire teams and a squad leader and his medic.
To use a faction, simply remove the factions you don't wish to use.

### Unit init

The following is the init line of the CO unit.

`[this, ["CO"], ["CO", "ColorYellow"]] call hull3_unit_fnc_init;`

![FIX IMAGE WITH HULL3 CALL]()

It will assign the gear class "CO" and create a yellow map marker with the text "CO" that will follow the group leader. Marker text also defines the groups name for the ORBAT.
 
`[this, ["AR"]] call hull3_unit_fnc_init;`

A second example of how the initialization looks for unit that doesn't have a map marker.

`[this, ["Car", "MX"]] call hull3_unit_fnc_init;`

This also applies for vehicles, where instead of `AR` or `CO` classes, you can use `Car`, `Armored` and `Truck` classes. The second parameter `MX` tells, which gear template to be used. Since the same vehicles are often used with more, than one faction, you can define the vehicle's faction instead the gear template. This has the benefot of vehicle gear following the changes of faction gear.

###`hull3_unit_fnc_init`
Adds gear and map makers to unit, vehicle or ammobox.

######Arguments
Name | Type | Required | Default value | Description
:----|:-----|:--------:|:-------------:|:-------------
`_unit` | Object | Yes |  | The unit, vehicle or ammobox that will be initialized
`_gearConfig` | Array | Yes |  | Contains the gear class and gear template, see below
`_markerConfig` | Array | No |  | Contains the marker text and color, see below

######`_gearConfig`
Name | Type | Required | Default value | Description
:----|:-----|:--------:|:-------------:|:-------------
`_gearClass` | String | Yes |  | The name of the gear class to be assigned
`_gearTemplate` | String | No | defined by faction mapping | The gear template to be used. Vehicles and ammoboxes can use faction names too

#######`_markerConfig`
Name | Type | Required | Default value | Description
:----|:-----|:--------:|:-------------:|:-------------
`_markerText` | String | Yes |  | The text of the marker created. Will also define the group name for the ORBAT
`_markerColor` | String | Yes |  | The color of the marker. For more information about the colors, read the [BI wiki](https://community.bistudio.com/wiki/setMarkerColor)

######Return
None

---

### Modules

Hull doesn't require any modules to be placed down in order to work, they are all added / activated by the addon itself.
In order to disable group markers, place down the "disable group markers" module. **Do not remove the map marker argument from the hull_unit_fnc_init as this will break the ORBAT.**
In order to disable the fire team markers, place down the "disable fire team markers" module.