The data configurations are stored in each **restcfg.json** file in the **conf** folder or subfolders within.

# restcfg.json

A restcfg.json document has two root properties:

* A **Source** property that defines the MapGuide Feature Source that will be enabled for REST-ful access.
* A **Representation** property that defines one or more representations that the configured Feature Source will be made available for. Each representation defines the name of the adapter that will handle incoming requests for that particular representation along with method-specific options for that particular adapter

### Source

The **Source** property looks like the following:
```
{
    "Source": {
        "Type": "MapGuide",
        "FeatureSource": "Library://Samples/Sheboygan/Data/Parcels.FeatureSource",
        "FeatureClass": "SHP_Schema:Parcels"
    }
}
```

The **Type** property must be set to "MapGuide"

The **FeatureSource** property must be set to the resource ID of the Feature Source that you want to enable REST-ful access to.

The **FeatureClass** property must be set to the specific Feature Class within the feature source that you want to enable REST-ful access to.

### Representation

The **Representation** property defines one or more accessible representations for your configured Feature Source, keyed on the extension of the representation. Each representation must specify the name of the adapter (via the **Adapter** property) that will handle requests for this particular representation, along with a **Methods** property that defines which HTTP methods are enabled for this particular representation.

Each representation has options that can be applied for that particular adapter.

An example representation configuration is shown below.

```
{
   "Representations": {
        "xml": {
            "Adapter": "FeatureSetXml",
            "Methods": {
                "GET": {
                    "MaxCount": 500
                },
                "POST": { },
                "PUT": { },
                "DELETE": { }
            }
        }
    }
}
```

The **xml** representation is handled by the **FeatureSetXml** adapter. It is configured to accept **GET**, **POST**, **PUT** and **DELETE** requests. For **GET** requests, the **MaxCount** property instructs the adapter to limit the XML response to 500 features maximum. Any HTTP method that is not specified under the **Methods** property will be rejected by the REST extension should a client make such requests.

# Folder structure to URI mapping

mapguide-rest uses the relative location of your restcfg.json files as a means of accessing that particular data source in a REST-ful manner.

Consider the following folder structure. Assume all these configuration files have an XML representation configured with **GET** method access.

```
conf
    infrastructure
        water
            restcfg.json  
        sewer
            restcfg.json
    property
        restcfg.json
```

Assuming the REST extension is accessible from http://localhost/mapguide/rest

To access the "water" data source as XML, the URL is: http://localhost/mapguide/rest/data/**infrastructure/water**/.xml

To access the "sewer" data source as XML, the URL is: http://localhost/mapguide/rest/data/**infrastructure/sewer**/.xml

To access the "property" data source as XML, the URL is: http://localhost/mapguide/rest/data/**property**/.xml

# Available Adapters

mapguide-rest currently provides the following adapters

 * **FeatureSetXml** provides XML representations of features in your configured Feature Source
    * Supported methods: **GET**, **POST**, **PUT** and **DELETE**
 * **FeatureSetGeoJson** providers a GeoJSON representation of features in your configured Feature Source
    * Supported methods: **GET**
 * **MapImage** providers a image-based representation of features in your configured Feature Source
    * Supported methods: **GET**