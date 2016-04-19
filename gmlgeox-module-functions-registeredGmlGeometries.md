# ggeo:registeredGmlGeometries
_Returns all names contained in the set of GML geometry names that are recognized during geometry validation_

## Description
The `ggeo:registeredGmlGeometries` function can be used to retrieve all names of GML geometry elements that are currently recognized during geometry validation. Geometry validation uses a default set of names (see [ggeo:validate](gmlgeox-module-functions-validate#recognized-geometry-types)). This set can be modified through other functions.

## Arguments and Return Type

This function does not have arguments.

| Return Type | Description |
| --- | --- |
| `xs:string` | The function returns a string containing the currently registered GML geometry element names (comma separated) |

## Examples

```XQuery
import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';
```

| XQuery Example | Result(s) | Explanation |
| --- | --- | --- |
| let $registeredGmlGeometries := ggeo:registeredGmlGeometries() return $registeredGmlGeometries | Curve, LineString, LinearRing, MultiCurve, MultiGeometry, MultiPoint, MultiPolygon, MultiSurface, Point, Polygon, Ring, Surface | The set of currently registered GML element names. |


## See Also

  * [ggeo:validate](gmlgeox-module-functions-validate)
  * [ggeo:registerGmlGeometry](gmlgeox-module-functions-registerGmlGeometry)
  * [ggeo:unregisterGmlGeometry](gmlgeox-module-functions-unregisterGmlGeometry)
  * [ggeo:unregisterAllGmlGeometries](gmlgeox-module-functions-unregisterAllGmlGeometries)

<br>
_Back to [GmlGeoX module overview](testproject_dev_modules_gmlgeox)_