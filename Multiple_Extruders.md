OSBS supports building several files for multiple extruders. To use this functionality, include the following string in the `.scad` file:

```
/* OSBS:build:2E */
```

The number (`2` above) specifies number of extruders. Up to 9 extruders is supported. So, for four extruders, use:

```
/* OSBS:build:4E */
```

For `n` extruders, OSBS will compile the file `n+1` times, each time incrementing the `osbs_selected_extruder` variable from `0` to `n`. You may use the variable inside the `.scad` file to render parts of the file.

The following function, defined in `_OSBSlib.scad` may come handy:

```
function osbs_extruder(extruder_number) = 
    osbs_selected_extruder == undef || osbs_selected_extruder == 0 
    ? true 
    : osbs_selected_extruder == extruder_number;
```

You may use it to conditionally render part of model if given extruder is selected. If the `osbs_selected_extruder` variable is not defined or equals to `0`, everything is rendered.

See the following sample file, `sample-mm.scad`:

```
// The following line is requied for file to be included in OSBS build
/* OSBS:build:2E */

// Include  OSBS library so we can use the osbs_extruder() function
use <_OSBSlib.scad>;

// Set the default values of variables; they may be changed later by OSBS
text = "DEFAULT";
diameter = 50;
thickness = 1;

if(osbs_extruder(1)) color("RoyalBlue") {
    cylinder(d = diameter, h = thickness);
}

if(osbs_extruder(2)) color("Firebrick") {
    translate([0, 0, thickness]) 
        linear_extrude(thickness / 2) 
            text(text = text, size = 6, halign = "center", valign = "center");
}
```

The `osbs_extruder(n)` function is used to determine parts that will be extruded using different extruder.

OSBS will render the following files:

* `sample-mm.stl` which is the full model.
* `sample-mm-E1.stl` which is the plate, shown in blue in preview, extruded with extruder #1.
* `sample-mm-E2.stl` which is the text, shown in red in preview, extruded with extruder #2.

Of course, you can combine multiple extruders with `.vars` files as mentioned above.