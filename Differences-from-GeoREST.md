The Data Configuration component of mapguide-rest provides [GeoREST](http://georest.org)-style publishing capabilities of your spatial data. The key differences from GeoREST are outlined below.

* mapguide-rest is written in PHP. GeoREST is written in C++. mapguide-rest is a simple drop-in install for any version of MapGuide that bundles PHP 5.3 or newer. GeoREST only works with specific versions of MapGuide/AIMS where pre-built binaries have been made for it.
* GeoREST is windows-only. mapguide-rest can work in Linux builds of MapGuide.
* MapGuide Feature Sources is the only supported configuration data source in mapguide-rest. Raw FDO or any other GeoREST data source types are not supported.
* mapguide-rest content templates have greater flexibility over GeoREST's ctemplate with support for conditional and looping constructs among other features offered by the [Smarty Template Engine](http://www.smarty.net/)
* GeoREST configuration documents are XML. mapguide-rest configuration documents are JSON. Syntax of mapguide-rest configuration documents are also different.
* mapguide-rest has yet to support the full set of available representations supported by GeoREST. Such support is currently in the process of being added.
  * OData
  * FDO XML Schema
  * GeoRSS