## Group Markers
## Custom Markers


### `hull3_marker_fnc_addCustomMarker`
Creates a marker with given configuration, that will "follow" the object with given delay.

###### Arguments
Name | Type | Required | Default value | Description
:----|:-----|:--------:|:-------------:|:-------------
`_object` | Object | Yes |  | The object that the marker will follow (unit, vehicle, trigger).
`_delay` | Number | No | `4` | The delay in seconds between marker updates.
`_shape` | String | No | `"ICON"` | The _shape of the marker. See [setMarkerShape](https://community.bistudio.com /wiki/setMarkerShape).
`_type` | String | No | `"Mil_Dot"` | The type of marker. See [marker types](https://community.bistudio.com/wiki/cfgMarkers).
`_color` | String | No | `"ColorPink"` | The color of the marker. See [setMarkerColor](https://community.bistudio.com/wiki/setMarkerColor).
`_size` | Array | No | `[1, 1]` | The size of the marker. See [setMarkerSize](https://community.bistudio.com/wiki/setMarkerSize).
`_text` | String | No | `""` | The text of the marker.

Note that, optional here means, that you can only ommit the arguments after last argument you specified. For example if you cannot call the function like this `[_unit, 2, "ICON", "Mil_Dot", "ColorPink"] call hull3_marker_fnc_addCustomMarker`. You have to specify every argument before the color.

###### Return
Name | Type | Description
:----|:-----|:-------------
`markerId` | Integer | The id of the marker. This can be used to de/activate, delete the marker.

###### Examples
###### `myCustomMarker = [_unit, 4, "ICON", "mil_objective", "ColorRed"] call hull3_marker_fnc_addCustomMarker`
---

### `hull3_marker_fnc_deactivateCustomMarker`
Deactivates the marker, meaning that the position of the marker won't be updated.

###### Arguments
Name | Type | Required | Default value | Description
:----|:-----|:--------:|:-------------:|:-------------
`_markerId` | Integer | Yes |  | The id returned when the marker was created.

###### Return

###### Examples
###### `myCustomMarker call hull3_marker_fnc_deactivateCustomMarker`
---

### `hull3_marker_fnc_activateCustomMarker`

Activates the marker, meaning that the position of the marker will be updated again.

###### Arguments
Name | Type | Required | Default value | Description
:----|:-----|:--------:|:-------------:|:-------------
`_markerId` | Integer | Yes |  | The id returned when the marker was created.

###### Return

###### Examples
###### `myCustomMarker call hull3_marker_fnc_activateCustomMarker`
---

### `hull3_marker_fnc_deleteCustomMarker`

Deletes the marker. It cannot be activated after it has been deleted.

###### Arguments
Name | Type | Required | Default value | Description
:----|:-----|:--------:|:-------------:|:-------------
`_markerId` | Integer | Yes |  | The id returned when the marker was created.

###### Return

###### Examples
###### `myCustomMarker call hull3_marker_fnc_deleteCustomMarker`