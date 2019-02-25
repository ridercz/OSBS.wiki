You may set the following variables at the beginning of the `build.cmd` or `build.sh` file:

```
SET OSBS_SCAD="C:\Program Files\OpenSCAD\openscad.com"
```
Path to OpenSCAD executable.

```
SET OSBS_TARGET_FOLDER=.\STL
```
Folder where the generated files are stored. Do not use ending backslash.

```
SET OSBS_TARGET_FORMAT=stl
```
Format of generated files. May be `stl`, `off`, `dxf` or `csg`.
