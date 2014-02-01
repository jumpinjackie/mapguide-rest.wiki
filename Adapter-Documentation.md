# Common Adapter Options

The following options below apply to any REST adapter.

## GET Method Options

* **MaxCount**: Applies a limit on the number of features to render in the response for the representation. If a filter would restrict the number of features returned, the value defined here will still override it. 

# FeatureSetXml Adapter Options

The FeatureSetXml adapter provides an XML representation of published spatial data. The XML follows the same FeatureSet XML schema of features returned by the mapagent in MapGuide.

The FeatureSetXml adapter supports GET, POST, PUT and DELETE methods. Methods which will be enabled for this data source are specified under the `Methods` section of the adapter configuration.

```
"xml": {
    "Adapter": "FeatureSetXml",
    "Methods": {
        "GET": { ... },
        "POST": { ... },
        "PUT": { ... },
        "DELETE": { ... }
    }
}
```

## GET Method Options


## POST Method Options

POST requests are enabled by specifying an empty JSON structure named "POST" under the `Methods` component of the representation configuration

```
"xml": {
    "Adapter": "FeatureSetXml",
    "Methods": {
        "POST": {}
    }
}
```

A POST request inserts features into the configured data source. To insert features, you must send an XML envelope structured as follows:

```
<FeatureSet>
    <Features>
        <Feature>
            <Property>
                <Name>Name</Name>
                <Value>My name property value</Value>
            </Property>
            <Property>
                <Name>Geometry</Name>
                <Value>POINT (1 2)</Value>
            </Property>
        </Feature>       
    </Features>
</FeatureSet>
```

A successful insert will return the following XML response containing the IDs of every inserted feature:

```
<UpdateFeaturesResult>
    <InsertResult>
        <FeatureSet>
            <Features>
                <Feature>
                    <Property>
                        <Name>ID</Name>
                        <Value>1</Value>
                    </Property>
                </Feature>
            </Features>
        </FeatureSet>
    </InsertResult>
</UpdateFeaturesResult>
```

## PUT Method Options

PUT requests are enabled by specifying an empty JSON structure named "PUT" under the `Methods` component of the representation configuration

```
"xml": {
    "Adapter": "FeatureSetXml",
    "Methods": {
        "PUT": {}
    }
}
```

A PUT request updates features in the configured data source. To update features, you must send an XML envelope structured as follows:

```
<UpdateOperation>
    <Filter>ID = 2</Filter>
    <UpdateProperties>
        <Property>
            <Name>Name</Name>
            <Value>Updated name property</Value>
        </Property>
        <Property>
            <Name>Geometry</Name>
            <Value>POINT (2 3)</Value>
        </Property>
    </UpdateProperties>
</UpdateOperation>
```

The `<Filter>` element represents an FDO filter of the features whose properties specified in this envelope will be updated with the new values specified within.

A successful update will return the following XML response containing the number of features updated by this operation:

```
<UpdateFeaturesResult>
    <UpdateResult>
        <ResultsAffected>1</ResultsAffected>
    </UpdateResult>
</UpdateFeaturesResult>
```

## DELETE Method Options

DELETE requests are enabled by specifying an empty JSON structure named "DELETE" under the `Methods` component of the representation configuration

```
"xml": {
    "Adapter": "FeatureSetXml",
    "Methods": {
        "DELETE": {}
    }
}
```

A DELETE request has no XML envelope, it takes a `filter` parameter which is the FDO filter that will determine which features will be deleted.

A successful delete operation returns the following XML response, indicating the number of features deleted

```
<UpdateFeaturesResult>
    <DeleteResult>
        <ResultsAffected>1</ResultsAffected>
    </DeleteResult>
</UpdateFeaturesResult>
```
# FeatureSetJson Adapter Options

The FeatureSetJson adapter provides a GeoJSON representation of published spatial data. The FeatureSetJson adapter only supports GET operations

## GET Method Options

# FeatureSetCsv Adapter Options

The FeatureSetCsv adapter provides a Comma Separated Values (CSV) representation of published spatial data. The FeatureSetCsv adapter only supports GET operations

## GET Method Options

# MapImage Adapter Options

The MapImage adapter provides a rendered map image representation of published spatial data. The MapImage adapter only supports GET operations

## GET Method Options

 * **MapDefinition**: Specifies the Map Definition which will be rendered.
 * **SelectionLayer**: Specifies the name of the layer which features will be selected from. Ideally, the layer should be pointing to the same configured Feature Source. Failing that, the pointed feature class should have the same identity property.
 * **ImageFormat**: Optional. Specifies the image format of the rendered map. Valid values are: `PNG`, `PNG8`, `GIF` and `JPG`. Defaults to `PNG` if not specified.
 * **ZoomFactor**: Specifies how much to multiply the extents of the bounding box of selected features to give the rendered image some extra "padding" with respect to the selected features inside it.
 * **ViewScale**: Specifies a specific scale at which to render the map and its selected features. If specified, zoom extent calculation is skipped and the value of **ZoomFactor** if specified, does nothing. This is useful for selected point features, where calculated extents are empty resulting in a calculated scale of 0.

# Template Adapter Options

The Template adapter provides a user-defined representation of published spatial data. Users define their representation through templates that will be rendered by the [Smarty Template Engine](http://www.smarty.net). The Template adapter only supports GET operations.

## GET Method Options

 * **MimeType**: The mime type of the templated content. You must specify a mime type to ensure that client applications will correctly interpret and handle your templated content.
 * **TransformTo**: Specifies the code of the Coordinate System to transform the geometry of each feature to
 * **Templates**: Specifies the path to the 4 templates used to display the various possible outputs of a template representation. All paths specified are relative to the location of the restcfg.json:
   * **Single**: The path to the template file to use for displaying individual features
   * **Many**: The path to the template file to use for displaying multiple features
   * **None**: The path to the template file to use for displaying a message when individual feature access returns no matching features
   * **Error**: The path to the template file to use for displaying any exception thrown during querying or output processing

## Template Design

Users must define 4 templates to handle the various possible outputs of a template representation:

 * Many: The template to show for multiple features
 * Single: The template to show for a single feature
 * None: The template to show when an individual feature access returns no matching features
 * Error: The template to show when an exception occurs during querying or output processing

### Smarty template basics

### "Many" template notes

### "Single" template notes

### "None" template notes

### "Error" template notes

### Geometry and Date formatters