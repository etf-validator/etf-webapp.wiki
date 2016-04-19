# ggeo:contains
_Tests if one geometry spatially contains another geometry_

## Description
The `ggeo:contains` function can be used to test if one geometry spatially contains another geometry.

NOTE: only a specific set of geometry types is supported. For further details, see [this page](gmlgeox-module-geometry-types-supported-by-spatial-operators).

## Arguments and Return Type

| Parameter Name | Type | Required/Optional | Default Value | Description |
| --- | --- | --- | --- | --- |
| node1| `node()` (must be a GML geometry element) | Required | _none_ | Represents the first geometry |
| node2| `node()` (must be a GML geometry element) | Required | _none_ | Represents the second geometry |

| Return Type | Description |
| --- | --- |
| `xs:boolean` | `true` if the first geometry spatially contains the second geometry |

## Examples

```XQuery
declare namespace gml='http://www.opengis.net/gml/3.2';

import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';

let $curve :=
    <gml:Curve gml:id="c1" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:segments>
        <gml:LineStringSegment interpolation="linear">
          <gml:posList count="2">1 0 1 3</gml:posList>
        </gml:LineStringSegment>
      </gml:segments>
    </gml:Curve>
    
let $point1 :=
    <gml:Point gml:id="p1" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:pos>1 1</gml:pos>
    </gml:Point>
    
let $point2 :=
    <gml:Point gml:id="p2" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:pos>10 10</gml:pos>
    </gml:Point>
```

| XQuery Example | Result(s) | Explanation |
| --- | --- | --- |
| let $check := ggeo:contains($curve, $point1) return $check | true | The curve contains point1. |
| let $check := ggeo:contains($curve, $point2) return $check | false| The curve does not contain point2. |

## See Also

  * [Geometry types supported by spatial operators](gmlgeox-module-geometry-types-supported-by-spatial-operators)
