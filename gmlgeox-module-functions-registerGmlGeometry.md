# ggeo:registerGmlGeometry
_Registers the name of a GML geometry to be recognized during geometry validation_

## Description
The `ggeo:registerGmlGeometry` function can be used to add the name of an additional GML geometry, so that the name is recognized during geometry validation (by default, only a specific set is recognized - see [ggeo:validate](gmlgeox-module-functions-validate#recognized-geometry-types) for further details.


## Arguments and Return Type

| Parameter Name | Type | Required/Optional | Default Value | Description |
| --- | --- | --- | --- | --- |
| nodeName | `xs:string` | Required| _none_ | name (simple, i.e. without namespace (prefix)) of a GML geometry element |

This function does not have a return value.

## Examples

```XQuery
import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';
```

| XQuery Example | Result(s) | Explanation |
| --- | --- | --- |
| let $add := ggeo:registerGmlGeometry('PolyhedralSurface') let $registeredGmlGeometries := ggeo:registeredGmlGeometries() return $registeredGmlGeometries | Curve, LineString, LinearRing, MultiCurve, MultiGeometry, MultiPoint, MultiPolygon, MultiSurface, Point, Polygon, PolyhedralSurface, Ring, Surface| The string 'PolyhedralSurface' has been added to the set of (default) registered GML element names. |


## See Also

  * [ggeo:validate](gmlgeox-module-functions-validate)
  * [ggeo:unregisterGmlGeometry](gmlgeox-module-functions-unregisterGmlGeometry)
  * [ggeo:unregisterAllGmlGeometries](gmlgeox-module-functions-unregisterAllGmlGeometries)
  * [ggeo:registeredGmlGeometries](gmlgeox-module-functions-registeredGmlGeometries)

<br>
_Back to [GmlGeoX module overview](testproject_dev_modules_gmlgeox)_