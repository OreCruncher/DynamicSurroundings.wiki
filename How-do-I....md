How do I...

[How do I turn off dust storm effects?](#how-do-I-turn-off-dust-storm-effects)

### How do I turn off dust storm effects?

Some players using shaders do not like the combined effect of Dynamic Surroundings dust storms and the shaders.  To turn off dust storms you will need to [create an external configuration file](https://github.com/OreCruncher/DynamicSurroundings/wiki/Tutorial:-Configuration-Files) that contains the following:

*Dynamic Surroundings v3.4.1.0+*

```
{
    "biomes": [
        {
            "conditions": "TRUE",
            "_comment": "DS v3.4.1.0+ Turns off dust effects for all biomes",
            "dust": false
        }
    ]
}
```

*Dynamic Surroundings pre v3.4.1.0*
```
{
    "biomes": [
        {
            "conditions": "*",
            "_comment": "DS pre v3.4.1.0 Turns off dust effects for all biomes",
            "dust": false
        }
    ]
}
```
