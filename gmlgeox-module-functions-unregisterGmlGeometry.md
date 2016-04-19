# ggeo:unregisterGmlGeometry
_Removes a names from the set of GML geometry names that are recognized during geometry validation_

## Description
The `ggeo:unregisterGmlGeometry` function can be used to remove the name of a GML geometry, so that it is not recognized during geometry validation (by default, only a specific set is recognized - see [ggeo:validate](gmlgeox-module-functions-validate#recognized-geometry-types) for further details).


## Arguments and Return Type

| Parameter Name | Type | Required/Optional | Default Value | Description |
| --- | --- | --- | --- | --- |
| nodeName | `xs:string` | Required | _none_ | name (simple, i.e. without namespace (prefix)) of a GML geometry element |

This function does not have a return value.

## Examples

```XQuery
import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';
```

| XQuery Example | Result(s) | Explanation |
| --- | --- | --- |
| let $x := ggeo:unregisterGmlGeometry('Curve') let $registeredGmlGeometries := ggeo:registeredGmlGeometries() return $registeredGmlGeometries | LineString, LinearRing, MultiCurve, MultiGeometry, MultiPoint, MultiPolygon, MultiSurface, Point, Polygon, Ring, Surface | The string 'Curve' has been removed from the set of registered GML element names. |


## See Also

  * [ggeo:validate](gmlgeox-module-functions-validate)
  * [ggeo:registerGmlGeometry](gmlgeox-module-functions-registerGmlGeometry)
  * [ggeo:unregisterAllGmlGeometries](gmlgeox-module-functions-unregisterAllGmlGeometries)
  * [ggeo:registeredGmlGeometries](gmlgeox-module-functions-registeredGmlGeometries)

<br>
_Back to [GmlGeoX module overview](testproject_dev_modules_gmlgeox)_