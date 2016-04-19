# ggeo:crosses
_Tests if one geometry spatially crosses another geometry_

## Description
The `ggeo:crosses` function can be used to test if one geometry spatially crosses another geometry.

NOTE: only a specific set of geometry types is supported. For further details, see [this page](gmlgeox-module-geometry-types-supported-by-spatial-operators).

## Arguments and Return Type

| Parameter Name | Type | Required/Optional | Default Value | Description |
| --- | --- | --- | --- | --- |
| node1| `node()` (must be a GML geometry element) | Required | _none_ | Represents the first geometry |
| node2| `node()` (must be a GML geometry element) | Required | _none_ | Represents the second geometry |

| Return Type | Description |
| --- | --- |
| `xs:boolean` | `true` if the first geometry spatially crosses the second geometry |

## Examples

```XQuery
declare namespace gml='http://www.opengis.net/gml/3.2';

import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';

let $curve1 :=
    <gml:Curve gml:id="c1" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:segments>
        <gml:LineStringSegment interpolation="linear">
          <gml:posList count="2">0 0 2 0</gml:posList>
        </gml:LineStringSegment>
      </gml:segments>
    </gml:Curve>

let $curve2 :=
    <gml:Curve gml:id="c2" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:segments>
        <gml:LineStringSegment interpolation="linear">
          <gml:posList count="2">1 1 1 -1</gml:posList>
        </gml:LineStringSegment>
      </gml:segments>
    </gml:Curve>
    
let $curve3 :=
    <gml:Curve gml:id="c3" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:segments>
        <gml:LineStringSegment interpolation="linear">
          <gml:posList count="2">0 2 2 2</gml:posList>
        </gml:LineStringSegment>
      </gml:segments>
    </gml:Curve>
```

| XQuery Example | Result(s) | Explanation |
| --- | --- | --- |
| let $check := ggeo:crosses($curve1, $curve2) return $check | true | Curve1 crosses curve2. |
| let $check := ggeo:crosses($curve1, $curve3) return $check | false| Curve1 does not cross curve3. |

## See Also

  * [Geometry types supported by spatial operators](gmlgeox-module-geometry-types-supported-by-spatial-operators)

<br>
_Back to [GmlGeoX module overview](testproject_dev_modules_gmlgeox)_