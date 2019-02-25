In default configuration, the `build.cmd` file is supposed to be placed in the same folder as your `.scad` files. The output `.stl` files are generated in the `.\STL` subfolder. The output folder name and format is configurable.

To build the `.scad` file using OSBS, include the following string anywhere in the file:

```
/* OSBS:build */
```

If the above string is present, the file is included in build. Otherwise it's ignored.

* [Building Multiple Versions Using Variables](Variables)
* [Building Files for Multiple Extruders](Multiple_Extruders)
* [Configuration](Configuration)

For complex example see the [Modular Price Tags](https://www.thingiverse.com/thing:3316622) thing on Thingiverse. 
