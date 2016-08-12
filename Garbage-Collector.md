### Introduction

The GC is used for cleaning up dead bodies, wrecks and groups during a mission, during testing we found one of the largest factors in negative client FPS and server FPS/CPS was high object counts. This implementation should mean that the server has less data to send the clients and should result in overall better performance.

### GC Settings

First and foremost it's very important that you have a good reason for doing this as disabling the GC will have a negative performance impact. If you just want to disable it on set objects, read down to the next section. The default GC settings are below and are found in [hull.h](https://github.com/kami-/hull3/blob/master/hull3/hull3.h#L303-L314).
``` c++
    class GarbageCollector {
        isEnabled = 1;
        canRemoveCorpses = 1;
        canRemoveWrecks = 1;
        canRemoveGroups = 1;
        corpseLimit = 40;
        corpseMaxTime = 600;
        wreckLimit = 10;
        wreckMaxTime = 600;
        groupMaxTime = 360;
        checkDelay = 60;
    };
```

You'll need to manually call this to your mission's ``` hull3\hull.h ``` files.

### Disabling GC on a specific object

Any object which is created in a dead/damaged state at **mission start** will be automatically excluded from the clean up array.

There may be certain situations where you want an object (`_object` being the name of vehicle) to be destroyed or damaged mid-mission, to ensure that it's not removed use the following code **on the server**:

``` sqf
if (isServer) then {_object setVariable ["hull_gc_canRemove", false]};
```