# GmlGeoX Module - Documentation for Test Project Developers

## Overview
This module provides a set of geometry processing functions:

* geometry validation:
    * [ggeo:validate](gmlgeox-module-functions-validate)
    * [ggeo:validateAndReport](gmlgeox-module-functions-validateAndReport)
    * related configuration functions:
        * [ggeo:registeredGmlGeometries](gmlgeox-module-functions-registeredGmlGeometries)
        * [ggeo:registerGmlGeometry](gmlgeox-module-functions-registerGmlGeometry)
        * [ggeo:unregisterGmlGeometry](gmlgeox-module-functions-unregisterGmlGeometry)
        * [ggeo:unregisterAllGmlGeometries](gmlgeox-module-functions-unregisterAllGmlGeometries)
* computing spatial relationships between two geometries:
    * [ggeo:contains](gmlgeox-module-functions-contains)
    * [ggeo:crosses](gmlgeox-module-functions-crosses)
    * [ggeo:equals](gmlgeox-module-functions-equals)
    * [ggeo:intersects](gmlgeox-module-functions-intersects)
    * [ggeo:isDisjoint](gmlgeox-module-functions-isDisjoint)
    * [ggeo:isWithin](gmlgeox-module-functions-isWithin)
    * [ggeo:overlaps](gmlgeox-module-functions-overlaps)
    * [ggeo:touches](gmlgeox-module-functions-touches)

**NOTE:** The functions recognize /support only specific sets of geometry types. Please see the documentation of the respective functions for details on which geometry types are recognized / supported.


## Import
The module can be imported into an XQuery as follows:
```XQuery
import module namespace ggeo = 'de.interactive_instruments.etf.bsxm.GmlGeoX';
```

