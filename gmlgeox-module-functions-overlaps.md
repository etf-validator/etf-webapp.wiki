# ggeo:overlaps
_Tests if one geometry spatially overlaps another geometry_

## Description
The `ggeo:overlaps` function can be used to test if one geometry spatially overlaps another geometry.

NOTE: only a specific set of geometry types is supported. For further details, see [this page](gmlgeox-module-geometry-types-supported-by-spatial-operators).

## Arguments and Return Type

| Parameter Name | Type | Required/Optional | Default Value | Description |
| --- | --- | --- | --- | --- |
| node1| `node()` (must be a GML geometry element) | Required | _none_ | Represents the first geometry |
| node2| `node()` (must be a GML geometry element) | Required | _none_ | Represents the second geometry |

| Return Type | Description |
| --- | --- |
| `xs:boolean` | `true` if the first geometry spatially overlaps the second geometry |

## Examples

```XQuery
declare namespace gml='http://www.opengis.net/gml/3.2';

import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';
    
let $surface1 :=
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
    
let $surface2 :=
    <gml:Surface gml:id="s2" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:patches>
        <gml:PolygonPatch interpolation="planar">
          <gml:exterior>
            <gml:Ring>
              <gml:curveMember>
                <gml:Curve gml:id="s2c1">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">0.5 0 1.5 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s2c2">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1.5 0 1.5 1</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s2c3">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1.5 1 0.5 1</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s2c4">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">0.5 1 0.5 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
            </gml:Ring>
          </gml:exterior>
        </gml:PolygonPatch>
      </gml:patches>
    </gml:Surface>
    
let $surface3 :=
    <gml:Surface gml:id="s3" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:patches>
        <gml:PolygonPatch interpolation="planar">
          <gml:exterior>
            <gml:Ring>
              <gml:curveMember>
                <gml:Curve gml:id="s3c1">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">10 0 11 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s3c2">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">11 0 11 1</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s3c3">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">11 1 10 1</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s3c4">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">10 1 10 0</gml:posList>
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
| let $check := ggeo:overlaps($surface1, $surface2) return $check | true | Surface1 overlaps surface2. |
| let $check := ggeo:overlaps($surface1, $surface3) return $check | false| Surface1 does not overlap surface3. |

## See Also

  * [Geometry types supported by spatial operators](gmlgeox-module-geometry-types-supported-by-spatial-operators)
