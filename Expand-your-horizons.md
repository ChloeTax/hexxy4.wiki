When you join a server with distant horizons / chunky, you'll only see terrain if you've visited the area before

if you want to see (default) terrain before having visited the area, you can follow these steps

TODO: make it good

make a world called `bobby-fallback` with the server seed (the world folder needs to be called this, so if renaming an existing world, you need to change the folder name too)

and make sure you have distant horizons and expanded ecosphere, and optionally bobby + chunky

when you log in, it'll start generating distant horizons terrain<br>when you've generated enough, copy the data from `<singleplayer path>` to `<server path>` and you're done

if you want to generate bobby terrain too then you'll need to run /chunky radius set <world radius> and /chunky border shape <world shape>
and then run /chunky start minecraft:overworld, and then you can pause/resume that at any time, real known server terrain will take priority, so you dont need to worry about losing server chunks if you run this

hexxycraft uses a border of 4096 radius and a hexagon shape, with a seed of `Iris`, that radius is also the default for distant horizons, so no changes are needed there

```
/chunky radius 4096
/chunky shape hexagon
/chunky start minecraft:overworld
/chunky start minecraft:the_end
/chunky start minecraft:the_nether
/chunky start oneironaut:noosphere
```