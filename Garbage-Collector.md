### Introduction

The GC is used for cleaning up dead bodies, wrecks and groups during a mission, during testing we found one of the largest factors in negative client FPS and server FPS/CPS was high object counts. This implementation should mean that the server has less data to send the clients and should result in overall better performance.

### GC Settings

First and foremost it's very important that you have a good reason for doing this as disabling the GC will have a negative performance impact. If you just want to disable it on set objects, read down to the next section. The default GC settings are below and are found in [hull.h](https://github.com/kami-/hull3/blob/master/hull3/hull3.h#L256-L267).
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
        maxTimeModifier = 0.7;
    };
```

You'll need to manually call this to your mission's ``` hull3\hull.h ``` files.

### Disabling GC on a specific object

**This is now automated and the below process is legacy, all destoryed/damaged objects on mission start are excluded from the GC**

There may be certain situations where you don't want an object to be cleaned up by the GC for gameplay purposes, to ensure that it's not removed use the following code **on the server**:

``` sqf
_object setVariable ["hull_gc_canRemove", false] 
```