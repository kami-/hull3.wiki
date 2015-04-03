A unit is initialized in its init field with an array of config entries. An entry consists of a name values.

* Example of entries: `[this, ["gear", "CO"], ["faction", "RU"], ["languages", ["en", 20]]] call hull3_unit_fnc_init;`

###Config Entries

#####`gear`
* *Reqired:* Yes
* *Values:* Valid gear class
* *Description:* Sets the unit's gear class. Note, that if the given class doesn't exist, it will fallback to the default one. You can always access the actual assigned gear class of a unit by `_unit getVariable "hull3_gear_class"`.
* *Examples:* 
    * `["gear", "AAR"]` - This will try to assign the `AAR` gear class to the unit

#####`faction`
* *Reqired:* No
* *Values:* Valid faction name
* *Default:* The unit's faction
* *Description:* Sets the unit's faction to be used by Hull3. Note, that this doesn't change the actual faction of the unit.
* *Examples:* 
    * `["faction", "RU"]` - This will force Hull3 to assign the gear and uniform templates and add the languages of the 'RU' faction regardless of the actual faction of the unit.

#####`marker`
* *Reqired:* No
* *Values:* Marker text, Marker color
* *Default:* None
* *Description:* Creates a group or unit marker for the given unit based on it's gear class. Group markers follow the leader of the group (who is the most senior **alive** group member), while unit markers will follow the unit only. Which marker is created by what gear class can be checked in [`hull3_marker_fnc_addGroupAndUnitMarker`](https://github.com/kami-/hull3/blob/master/hull3/marker_functions.sqf#L50).
* *Examples:* 
    * `["marker", "A1", "ColorRed"]` - This will create a red marker with `A1` text.

#####`languages`
* *Reqired:* No
* *Values:* `[language_id, percent chance]` pairs
* *Default:* None
* *Description:* Adds given languages with the given chancce to the unit's spoken languages. The language IDs have to exist in ACRE config.
* *Examples:* 
    * `["languages", ["fr", 10], ["de", 50]]` - The unit will be able to speak French with a 10% chance and German with a 50% chance
