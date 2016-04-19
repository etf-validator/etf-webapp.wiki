# Geometry Types Supported by Spatial Operators

The identification of spatial relationships between two geometries is based upon an internal conversion to JTS geometry objects, supported by the deegree framework. For some geometry types this requires linearization, resulting in a loss of precision.

<br>
The following geometry types are supported by the spatial relationship operators:

 * GM_Point
 * Curve types:
    * GM_Curve
    * GM_Ring
    * GM_LinearRing
    * GM_LineString
    * GM_OrientedCurve (orientation is ignored when computing the JTS geometry)
 * Curve segment types (linearization will often be used):
    * GM_Arc (will be linearized)
    * GM_Circle (will be linearized)
    * GM_LineString
    * GM_CubicSpline (will be linearized)
    * GM_ArcString (will be linearized)
    * GM_GeodesicString (apparently no linearization - with code from deegree 3.4-pre22-SNAPSHOT)
 * Surface types:
    * GM_Surface
    * GM_PolyhedralSurface
    * GM_OrientableSurface (orientation is ignored when computing the JTS geometry)
 * Surface patch types (also if a surface has more than one patch):
    * GM_Polygon
 * Composite types:
    * GM_Composite (implemented as deegree CompositeGeometry)
    * GM_CompositePoint
    * GM_CompositeCurve
    * GM_CompositeSurface
 * Multi geometry types:
    * GM_Aggregate (implemented as deegree MultiGeometry)
    * GM_MultiPoint
    * GM_MultiCurve
    * GM_MultiSurface

<br>
The following geometry types are **NOT** supported by the spatial relationship operators: 

 * GM_Solid
 * Curve segment types:
    * GM_ArcByBulge
    * ArcByCenterPoint
    * GM_ArcStringByBulge
    * GM_Bezier
    * GM_BSplineCurve
    * CircleByCenterPoint
    * GM_Clothoid
    * GM_Geodesic
    * GM_OffsetCurve
    * GM_Conic
 * Surface types:
    * GM_TriangulatedSurface
    * GM_Tin
    * GM_ParametricCurveSurface
    * GM_GriddedSurface
    * GM_BilinearGrid
    * GM_BicubicGrid
    * GM_Cone
    * GM_Cylinder
    * GM_Sphere
    * GM_BSplineSurface
 * Composite types:
    * GM_CompositeSolid
 * Multi geometry types:
    * GM_MultiSolid

<br>
_Back to [GmlGeoX module overview](testproject_dev_modules_gmlgeox)_