# ggeo:validate
_Checks if the GML geometries contained in a node are valid_

NOTE: The difference to the [ggeo:validateAndReport](gmlgeox-module-functions-validateAndReport) method is the type and content of the return value. 
* ggeo:validate only returns a string with a mask that indicates which tests passed, were skipped, or failed. 
* ggeo:validateAndReport returns an XML element that also contains such a string, but also contains a boolean specifying if the validation was successfull in general as well as validation messages with further details about errors.

## Description
The `ggeo:validate` function supports several geometry validation tasks. 

Validation is performed on GML elements inside a given XML node. That means that the node does not necessarily need to represent a GML element. It can – as an example - also be a feature collection. Note: only GML elements that are recognized are validated (for further information, see the subsection [Recognized Geometry Types](#recognized-geometry-types)).

Validation consists of a number of tasks, which can be activated / deactivated as required when calling this function (via the `testMask` parameter):

| Position | Validation Task Name | Description |
| --- | --- | --- |
| 1 | General Validation | This task validates the given geometry using the validation functionality of both deegree and JTS. |
| 2 | Polygon Patch Connectivity | Checks that multiple polygon patches within a single surface are connected. |
| 3 | Repetition of Position in CurveSegments | Checks that consecutive positions within a CurveSegment are not equal. |

Note: please see the subsections for each validation task for further details (including the individual validation behavior and potential restrictions).


### Recognized Geometry Types
Internally, the function code scans through the content of the given XML node. Whenever it encounters a GML element, it checks if the element belongs to a known GML namespace and if the element name is contained in a set of recognized GML types. If both conditions are fulfilled, the element is parsed and validated.

Recognized namespaces are:
  * http://www.opengis.net/gml
  * http://www.opengis.net/gml/3.2

(Thus, GML 3.3 elements are currently not supported).

By default the names of the following GML geometry elements are recognized:
  * Point,
  * Polygon
  * Surface
  * Curve
  * LinearRing
  * MultiPolygon
  * MultiGeometry
  * MultiSurface
  * MultiCurve
  * Ring
  * LineString

This set can be modified in an XQuery via the following helper functions:
  * [ggeo:registerGmlGeometry](gmlgeox-module-functions-registerGmlGeometry)
  * [ggeo:unregisterGmlGeometry](gmlgeox-module-functions-unregisterGmlGeometry)
  * [ggeo:unregisterAllGmlGeometries](gmlgeox-module-functions-unregisterAllGmlGeometries)
  * [ggeo:registeredGmlGeometries](gmlgeox-module-functions-registeredGmlGeometries)

### Validation Task: General Validation

_NOTE: within the `testMask` input parameter of this function, this validation task has position 1 (on a 1-based index)._
 
Performs geometry validation as implemented by the deegree framework and by the JTS Topology Suite (JTS).

<br>
Deegree geometry validation includes (copied from the javadoc of the deegree GeometryValidator class):

  * Points
    * No constraints, Point geometries are always topologically valid. 
  * Curves
    * CURVE_DISCONTINUITY: The end point of a segment n does not coincide with the start point of segment n+1.
    * CURVE_SELF_INTERSECTION: Curve intersects itself.
  * Rings
    * The above events are also generated for Ring geometries (as they are a generally just closed Curves). Additionally, the following events may occur:
    * RING_NOT_CLOSED: The end point does not coincide with the start point.
    * RING_SELF_INTERSECTION: Ring intersects itself.
  * PolygonPatches (= planar surfaces)
    * The boundaries of a PolygonPatch are Rings, which are tested and may generate the above events. Additionally, the following events may occur:
    * EXTERIOR_RING_CCW: The control points of an exterior ring (i.e. the shell) does not follow counter-clockwise order.
    * INTERIOR_RING_CW: The control points of an interior ring (i.e. a hole) of a PolygonPatch does not follow clockwise order.
    * INTERIOR_RINGS_TOUCH: Two interior rings touch.
    * INTERIOR_RINGS_INTERSECTS: Two interior rings intersect.
    * INTERIOR_RINGS_WITHIN: An interior ring lies inside another.
    * EXTERIOR_RING_TOUCHES_INTERIOR: An interior ring touches the shell.
    * EXTERIOR_RING_INTERSECTS_INTERIOR: An interior ring intersects the shell.
    * EXTERIOR_RING_WITHIN_INTERIOR: The exterior ring lies inside an interior ring.
  * MultiGeometries
    * Members are tested individually for the above events.

<br>
JTS geometry validation includes (extracted from the source code and javadoc of JTS):

  * Point & MultiPoint:
    * Checks that the coordinates of the point are valid for processing, i.e. that their x and y ordinates are in the range of the floating point representation.
  * LinearRing:
    * Checks the validity of the coordinates.
    * Checks that the ring is closed.
    * Checks that the ring has more than three points.
    * Checks that the ring does not self-intersect (except of course at its endpoints).
  * LineString:
    * Checks the validity of the coordinates.
    * Checks that the LineString has more than one point.
  * Polygon / MultiPolygon:
    * Performs the checks for LinearRing
    * Checks that the area is consistent. This includes:
      * test that two rings of the polygon intersect 
      * test for duplicate rings (rings that are topologically equal)
    * Checks that each hole is inside the polygon shell.
    * Checks that no hole is nested inside another hole.
    * Checks that the interior of a polygon is connected.
  * GeometryCollection:
    * Checks each individual geometry from the collection, as described before.

### Validation Task: Polygon Patch Connectivity

_NOTE: within the `testMask` input parameter of this function, this validation task has position 2 (on a 1-based index)._

This task checks that multiple polygon patches within a surface are connected. 

The task is implemented as follows: Each polygon patch is converted into a JTS Polygon. Then the union of all polygons is created. If the union geometry is a JTS Polygon then the surface is connected - otherwise it is not. 

Checks: 
  * Surface (including PolyhedralSurface, CompositeSurface, and OrientableSurface)
    * Only PolygonPatch is allowed as surface patch - all surfaces that contain a different type of surface patch are ignored.
  * The elements of multi and composite geometries (except Multi- and CompositeSolids).
Does NOT check the surfaces within solids!

If the tested geometry is a connected surface, a point, a curve, multi- or composite geometry that only consists of these geometry types, the check will suceed. Otherwise the check will fail. Thus, the validation task will fail whenever a solid is encountered or if a surface is not connected.


### Validation Task: Repetition of Position in CurveSegments

_NOTE: within the `testMask` input parameter of this function, this validation task has position 3 (on a 1-based index)._

Checks that two consecutive points in a posList - within a CurveSegment - are not equal. 

Checks: 
  * Curve, LineString, OrientableCurve, Ring
    * The following CurveSegment types are supported: Arc, ArcString, CubicSpline, GeodesicString, LineStringSegment
  * The exterior and interior rings of polygon patches (contained within Surface, Polygon, PolyhedralSurface, TriangulatedSurface, Tin, or OrientableSurface) - NOTE: all other types of surface patches are currently ignored!
  * The elements of multi and composite geometries

Does NOT check curve segments within solids!


## Arguments and Return Type

| Parameter Name | Type | Required/Optional | Default Value | Description |
| --- | --- | --- | --- | --- |
| node | `node()` | Required | _none_ | The XML element node on which geometry validation shall be performed. Does not necessarily be a GML element itself - validation will scan the contents of the node and validate recognized GML elements. |
| testMask | `xs:string` | Optional | '111' | Specifies which validation tasks shall be performed. The parameter value represents a mask, where the character '1' at the position of a specific validation task (assuming a 1-based index) specifies that the test shall be performed. If the mask does not contain a character at the position of a specific validation task (because the mask is empty or the length is smaller than the position), then the test will be executed. Thus, if an empty string is provided as parameter value, all tests will be executed. |

| Return Type | Description |
| --- | --- |
| `xs:string` | The function returns a string that also represents a mask. It contains the test results encoded as characters - one at each position (1-based index) of the available tests: 'V' indicates that the test passed, i.e. that the geometry is valid according to that test. 'F' indicates that the test failed. 'S' indicates that the test was skipped. |

## Examples

### Example 1 - General Validation

```XQuery
declare namespace gml='http://www.opengis.net/gml/3.2';
declare namespace xsi='http://www.w3.org/2001/XMLSchema-instance';
declare namespace xlink='http://www.w3.org/1999/xlink';

import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';

let $valid_node :=
   <gml:Surface gml:id="valid" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:patches>
        <gml:PolygonPatch interpolation="planar">
          <gml:exterior>
            <gml:Ring>
              <gml:curveMember>
                <gml:Curve gml:id="vc1">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">0 0 1 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="vc2">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1 0 1 1</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="vc3">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1 1 0 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
            </gml:Ring>
          </gml:exterior>
        </gml:PolygonPatch>
      </gml:patches>
    </gml:Surface>
    
let $invalid_node :=
   <gml:Surface gml:id="invalid" srsName="urn:adv:crs:ETRS89_UTM32">
   <!-- exterior ring is oriented clockwise, making it invalid -->
      <gml:patches>
        <gml:PolygonPatch interpolation="planar">
          <gml:exterior>
            <gml:Ring>
              <gml:curveMember>
                <gml:Curve gml:id="ivc1">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">0 0 1 1</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="ivc2">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1 1 1 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="ivc3">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1 0 0 0</gml:posList>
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
| let $check := ggeo:validate($valid_node) return $check | VVV | No test mask was provided, thus all tests were performed. The checked surface is valid, thus 'V' is stated for all tests. |
| let $check := ggeo:validate($invalid_node) return $check | FVV | No test mask was provided, thus all tests were performed. The checked surface is invalid (clockwise orientation of exterior ring), thus 'F' is stated for the first test. |

### Example 2 - Polygon Patch Connectivity

```XQuery
declare namespace gml='http://www.opengis.net/gml/3.2';

import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';

let $node :=
   <gml:Surface gml:id="surface" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:patches>
        <gml:PolygonPatch interpolation="planar">
          <gml:exterior>
            <gml:Ring>
              <gml:curveMember>
                <gml:Curve gml:id="s_1c1">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">0 0 1 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s_1c2">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1 0 1 1</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s_1c3">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">1 1 0 0</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
            </gml:Ring>
          </gml:exterior>
        </gml:PolygonPatch>
        <gml:PolygonPatch interpolation="planar">
          <gml:exterior>
            <gml:Ring>
              <gml:curveMember>
                <gml:Curve gml:id="s_2c1">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">3 3 4 3</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s_2c2">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">4 3 4 4</gml:posList>
                    </gml:LineStringSegment>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
              <gml:curveMember>
                <gml:Curve gml:id="s_2c3">
                  <gml:segments>
                    <gml:LineStringSegment interpolation="linear">
                      <gml:posList count="2">4 4 3 3</gml:posList>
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
| let $check := ggeo:validate($node,'11') return $check | VFS | The polygon patches are not connected, thus the (second) test failed. General validation, however, succeeded. The test mask indicates that only the first two tests shall be performed, thus the third test was skipped ('S'). |

### Example 3 - Repetition of Position in CurveSegments

```XQuery
declare namespace gml='http://www.opengis.net/gml/3.2';

import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';

let $node1 :=
    <gml:Curve gml:id="curve" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:segments>
        <gml:LineStringSegment interpolation="linear">
          <gml:posList count="4">0 0 1 0 2 0 2 0</gml:posList>
        </gml:LineStringSegment>
      </gml:segments>
    </gml:Curve>
    
let $node2 :=
    <gml:Curve gml:id="curve" srsName="urn:adv:crs:ETRS89_UTM32">
      <gml:segments>
        <gml:LineStringSegment interpolation="linear">
          <gml:posList count="4">0 0 1 0 2 0</gml:posList>
        </gml:LineStringSegment>
      </gml:segments>
    </gml:Curve>
```

| XQuery Example | Result(s) | Explanation |
| --- | --- | --- |
| let $check := ggeo:validate($node1,'001') return $check | SSF | The curve contains a repetition of position (2,0), thus the test failed ('F' in third position). The test mask indicates that only the third test shall be performed, thus the first two tests were skipped ('S'). |
| let $check := ggeo:validate($node2,'001') return $check | SSV | This time the curve no longer contains a repetition of position (2,0), thus the input is valid ('V' in third position). The test mask indicates that only the third test shall be performed, thus the first two tests were skipped ('S'). |

## See Also

  * [ggeo:validateAndReport](gmlgeox-module-functions-validateAndReport)
  * [ggeo:registerGmlGeometry](gmlgeox-module-functions-registerGmlGeometry)
  * [ggeo:unregisterGmlGeometry](gmlgeox-module-functions-unregisterGmlGeometry)
  * [ggeo:unregisterAllGmlGeometries](gmlgeox-module-functions-unregisterAllGmlGeometries)
  * [ggeo:registeredGmlGeometries](gmlgeox-module-functions-registeredGmlGeometries)