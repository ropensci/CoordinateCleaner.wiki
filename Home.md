Welcome to the CoordinateCleaner wiki!

CoordinateCleaner is an R-package and shiny app to automatically clean geographic species' occurrence records from biological collection databases. The package implements functions to test individual records (`CleanCoordinates`) to identify problems such as records assigned to country or province centroids, the open ocean, the GBIF headquarters, urban areas or the location of biodiversity institutions (museums, zoos, botanical gardens, universities). Furthermore identifies per species outliers, zero coordinates, identical latitude/longitude and invalid coordinates. Also implements an algorithm to identify data sets with a significant proportion of rounded coordinates. Furthermore the package implements a novel algorithm to identify data sets with a significant fraction of rounded coordinates (`CleanCoordinatesDS`). This wiki has more information on:

* [Quick-start: How to run CoordinateCleaner](https://github.com/azizka/CoordinateCleaner/wiki/1.-Quick-start:-How-to-run-CoordinateCleaner)
* [Identifying problematic records: `CleanCoordinates`](https://github.com/azizka/CoordinateCleaner/wiki/_new?wiki%5Bname%5D=_Sidebar)
* [Identifying problematic data sets: `CleanCoordinatesDS`](https://github.com/azizka/CoordinateCleaner/wiki/3.-Identifying-problematic-data-set:-CleanCoordinatesDS)
* [Pipe and tidyverse compatible CoordinateCleaner]()