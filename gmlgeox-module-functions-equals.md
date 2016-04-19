# ggeo:equals
_Tests if one geometry spatially equals another geometry_

## Description
The `ggeo:equals` function can be used to test if one geometry spatially equals another geometry.

NOTE: only a specific set of geometry types is supported. For further details, see [this page](gmlgeox-module-geometry-types-supported-by-spatial-operators).

## Arguments and Return Type

| Parameter Name | Type | Required/Optional | Default Value | Description |
| --- | --- | --- | --- | --- |
| node1| `node()` (must be a GML geometry element) | Required | _none_ | Represents the first geometry |
| node2| `node()` (must be a GML geometry element) | Required | _none_ | Represents the second geometry |

| Return Type | Description |
| --- | --- |
| `xs:boolean` | `true` if the first geometry spatially equals the second geometry |

## Examples

```XQuery
declare namespace gml='http://www.opengis.net/gml/3.2';

import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';
    
let $point1 :=
    <gml:Point gml:id="p1" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:pos>1 1</gml:pos>
    </gml:Point>
   
let $point2 :=
    <gml:Point gml:id="p2" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:pos>1 1</gml:pos>
    </gml:Point>
     
let $point3 :=
    <gml:Point gml:id="p2" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:pos>10 10</gml:pos>
    </gml:Point>
```

| XQuery Example | Result(s) | Explanation |
| --- | --- | --- |
| let $check := ggeo:equals($point1, $point2) return $check | true | Point1 equals point2. |
| let $check := ggeo:equals($point1, $point3) return $check | false| Point1 does not equal point3. |

## See Also

  * [Geometry types supported by spatial operators](gmlgeox-module-geometry-types-supported-by-spatial-operators)

<br>
_Back to [GmlGeoX module overview](testproject_dev_modules_gmlgeox)_