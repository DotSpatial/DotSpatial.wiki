Sometimes, during re-projection you may get `GridShiftMissingException`. This means, that for correct re-projection you'll need a [grid shift file](https://proj.org/usage/transformation.html#grid-based-datum-adjustments). 
There are a lot of grid shift files, and including all of them into DotSpatial will cause growing of DotSpatial binaries. See discussion at this [issue](https://github.com/DotSpatial/DotSpatial/issues/27).

But luckily, we providing a way to use custom grid shifts file, i.e. you always can load necessary file as shown below:

```

// Somewhere in app initialization....
// This needs to be done only once.

// This will load all custom grid shifts from GeogTransformGrids folder and it's subfolders
GridShift.InitializeExternalGrids("GeogTransformGrids", true);

```

Some of grid shifts files you can find inside DotSpatial [repo](https://github.com/DotSpatial/DotSpatial/tree/master/Source/Core/DotSpatial.Projections/Nad/GridShifts). Please note, they are zip archives, so you'll need to unzip them at first.

If you want to suppress throwing of `GridShiftMissingException`, simply set
```
// This supress raising of GridShiftMissingException
GridShift.ThrowGridShiftMissingExceptions = false;
```
In this case, will be no more `GridShiftMissingException`, but potentially this will cause incorrect result coordinates.