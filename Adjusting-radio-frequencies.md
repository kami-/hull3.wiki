For some missions you might want to have different sides sharing the same radio channels, there are multiple ways of doing this but if don't want to adjust the side of group then you can manually change the ACRE steppings so they can share the same frequencies.

## Hull.h

In the ```hull3\hull.h``` file simple add the following code and modify it so both sides share the same steps. Defaults can be found [here](https://github.com/kami-/hull3/blob/master/hull3/hull3.h#L283-L289).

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

## Additional considerations

By default in Hull, different sides speak different languages, make sure to adjust spoken languages to match sides sharing the same radio channels