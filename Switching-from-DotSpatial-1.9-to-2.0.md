Be aware that code written for DotSpatial 1.9 will not work with DotSpatial 2.0 out of the box because DotSpatial.Topology was replaced by DotSpatial.GeoAPI and DotSpatial.NetTopologySuite ([#786](https://github.com/DotSpatial/DotSpatial/issues/786)).

To move from 1.9 to 2.0 you'll have to do the following things:

1. Replace your old dlls with the current dlls from the [Latest available build from master branch](https://ci.appveyor.com/api/projects/mogikanin/dotspatial/artifacts/Source/bin/Release.zip?branch=master) link from the [main page](https://github.com/DotSpatial/DotSpatial).
2. Replace all calls to DotSpatial.Topology by either DotSpatial.GeoAPI, DotSpatial.NetTopologySuite or DotSpatial.NTSExtension depending on where things were moved.
3. Replace **Feature.BasicGeometry** calls by **Feature.Geometry** calls.
3. Replace **Geometry.FromBasicGeometry(Feature.BasicGeometry)** calls by **Feature.Geometry** calls.
4. Use **Feature.Geometry** instead of **Feature** for all Geometry based operations.
5. Correct spelling of objects that were renamed (e.g WkbReader is now written WKBReader).

If you have problems switching just create an issue and we'll try to help you.

