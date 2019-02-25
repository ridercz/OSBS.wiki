In many cases you want to build multiple versions of files. In OpenSCAD, this may be achieved using variables. See for example the following file `sample-sm.scad`, where text on disc and the disc dimensions are configurable:

```
// The following line is requied for file to be included in OSBS build
/* OSBS:build */

// Set the default values of variables; they may be changed later by OSBS
text = "DEFAULT";
diameter = 50;
thickness = 1;

cylinder(d = diameter, h = thickness);
translate([0, 0, thickness]) 
    linear_extrude(thickness / 2) 
        text(text = text, size = 6, halign = "center", valign = "center");
```

To build multiple versions of files, create file with the same name, but add the `.vars` extensions - ie. `sample-sm.scad.vars`:

```
# Lines starting with hash are comments and are ignored
small:  text = "SMALL"; diameter = 30;
medium: text = "MEDIUM";
large:  text = "LARGE"; diameter = 75;
```

Each line has the following form:

```
label: commands;
```

* `label` is name of given variant. It may contain any characters that are valid in file name, as it will be part of resulting file name, separated with `-`. So the file `something.scad` with variant `label` would result into file named `something-label.scad`.
* `commands` are any valid OpenSCAD commands, including the terminating `;`. Generally it would be one or more variable assigments (see example above), but it might be anything. Everything after `:` is added at the end of `.scad` file and executed.

## Using Special Characters

If you are using special characters in your variable values (like letters with diacritic marks), the `.vars` file must be in the same encoding as the original `.scad` file, UTF-8 without BOM. Otherwise the characters come out garbled. If BOM [byte order mark](https://en.wikipedia.org/wiki/Byte_order_mark) is present, the Windows version will not parse the `.vars` file correctly.