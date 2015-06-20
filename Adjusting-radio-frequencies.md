## Introduction

For some missions you might want to have different sides sharing the same radio channels, there are multiple ways of doing this but if don't want to adjust the side of group then you can manually change the ACRE steppings so they can share the same frequencies.

## Hull.h

In the hull.h file simple add the following code and modify it so both sides share the same steps.

Default:
```c++
    class ACRE {
        class Steps {
            channel = 1;
            west = 0.2;
            east = 0.4;
            resistance = 0.6;
            default = 0.8;
        };
    };
```

BLUFOR and OPFOR sharing same frequencies:
```c++
    class ACRE {
        class Steps {
            channel = 1;
            west = 0.2;
            east = 0.2;
            resistance = 0.6;
            default = 0.8;
        };
    };
```
