# ggeo:isWithin
_Tests if one geometry is spatially within another geometry_

## Description
The `ggeo:isWithin` function can be used to test if one geometry is spatially within another geometry.

NOTE: only a specific set of geometry types is supported. For further details, see [this page](gmlgeox-module-geometry-types-supported-by-spatial-operators).

## Arguments and Return Type

| Parameter Name | Type | Required/Optional | Default Value | Description |
| --- | --- | --- | --- | --- |
| node1| `node()` (must be a GML geometry element) | Required | _none_ | Represents the first geometry |
| node2| `node()` (must be a GML geometry element) | Required | _none_ | Represents the second geometry |

| Return Type | Description |
| --- | --- |
| `xs:boolean` | `true` if the first geometry is spatially within the second geometry |

## Examples

```XQuery
declare namespace gml='http://www.opengis.net/gml/3.2';

import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';
    
let $point :=
    <gml:Point gml:id="p1" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:pos>0.5 0.5</gml:pos>
    </gml:Point>
    
let $curve :=
    <gml:Curve gml:id="c1" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:segments>
        <gml:LineStringSegment interpolation="linear">
          <gml:posList count="2">0.5 0 0.5 7</gml:posList>
        </gml:LineStringSegment>
      </gml:segments>
    </gml:Curve>
    
let $surface :=
    <gml:Surface gml:id="s1" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:patches>
        <gml:PolygonPatch interpolation="planar">
          <gml:exterior>
            <gml:Ring>
              <gml:curveMember>
                <gml:Curve gml:id="s1c1">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">0 0 1 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s1c2">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1 0 1 1</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s1c3">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1 1 0 1</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s1c4">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">0 1 0 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
            </gml:Ring>
          </gml:exterior>
        </gml:PolygonPatch>
      </gml:patches>
    </gml:Surface>
```

| XQuery Example | Result(s) | Explanation |
| --- | --- | --- |
| let $check := ggeo:isWithin($point, $surface) return $check | true | The point is within the surface. |
| let $check := ggeo:isWithin($curve, $surface) return $check | false | The curve is not within the surface (it crosses it, but is not completely within the surface). |

## See Also

  * [Geometry types supported by spatial operators](gmlgeox-module-geometry-types-supported-by-spatial-operators)
