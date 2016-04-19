# ggeo:unregisterAllGmlGeometries
_Removes all names from the set of GML geometry names that are recognized during geometry validation_

## Description
The `ggeo:unregisterAllGmlGeometries` function can be used to remove all names of GML geometry elements. This can be useful to quickly remove all default names (see [ggeo:validate](gmlgeox-module-functions-validate#recognized-geometry-types)) before adding the names of only those GML elements that are relevant for a specific validation run.

## Arguments and Return Type

This function neither has arguments nor a return value.

## Examples

```XQuery
import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';
```

| XQuery Example | Result(s) | Explanation |
| --- | --- | --- |
| let $x := ggeo:unregisterAllGmlGeometries() let $registeredGmlGeometries := ggeo:registeredGmlGeometries() return $registeredGmlGeometries | _the empty string_ | The set of registered GML element names has been cleared. |


## See Also

  * [ggeo:validate](gmlgeox-module-functions-validate)
  * [ggeo:registerGmlGeometry](gmlgeox-module-functions-registerGmlGeometry)
  * [ggeo:unregisterGmlGeometry](gmlgeox-module-functions-unregisterGmlGeometry)
  * [ggeo:registeredGmlGeometries](gmlgeox-module-functions-registeredGmlGeometries)

<br>
_Back to [GmlGeoX module overview](testproject_dev_modules_gmlgeox)_