# Common Adapter Options

The following options below apply to any REST adapter.

## GET Method Options

* **MaxCount**: Applies a limit on the number of features to render in the response for the representation. If a filter would restrict the number of features returned, the value defined here will still override it. 
* **PageSize**: If defined, will result in the query results being paginated. In a "many" template, the maximum number of results that will be displayed will be this value if defined. Moving to different "pages" of data is controlled by passing a `page` request parameter and specifying the page number. If this property is specified and no `page` request parameter is specified, the first "page" of data is loaded.
* **Properties**: An array of property names that will be applied to the query. By default, a query will include values for all properties in a feature class, setting this property will only cause values of the properties in this list to be returned in the query result. If you do apply an explicit property list, be sure to also include the name of the geometry property, otherwise representations that rely on the geometry property of the feature class will fail to render.
* **ComputedProperties**: An object of key-value pairs defining computed properties to include in the query result. The key is the name (alias) of the computed property. The value is the FDO expression for the computed property.
* **TransformTo**: Specifies the CS-Map code of the Coordinate System to transform any geometries into. This property only has an effect on representations where a feature's geometry is outputted. For example, this setting has no effect on the MapImage adapter as it only collects the unique identifiers of every feature (to build a selection set for rendering the map) and does nothing with the geometries.

## Optional GET request parameters

* **filter**: Specifies a FDO filter string to be applied to the query used to produce the result set for your representation.
* **bbox**: Specifies a bounding box filter to be applied to the query used to produce the result set for your representation. It complements the **filter** parameter if specified (ie. The spatial filter is logically-AND combined with the filter)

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

**NOTE**: For any PUT and DELETE requests shown below, you can use POST with `X-HTTP-Method-Override` set to `PUT` or `DELETE` if your web server does not allow the use of PUT and DELETE.

## Security and access control (IMPORTANT)

Currently as of the v0.6 release, all access will take place under the Anonymous MapGuide user. This includes any POST/PUT/DELETE operations. [For the next release, we will implement necessary controls so that only authorized users can access your published data sources](https://github.com/jumpinjackie/mapguide-rest/issues/43)

## A special note about DateTime values for PUT and POST

To insert or update date time properties, your date must be in the following format:

`YYYY-MM-DD hh:mm:ss`

Even if your date does not require a time component, you still must specify this part of the datetime string. The easiest thing to do is specify `00:00:00` for the time component in such cases.

The current implementation does not support specifying microsecond precision. Any `MgDateTime` that is parsed from the given string, will not have the microsecond component set.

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

The `<Filter>` element represents an FDO filter of the features whose properties specified in this envelope will be updated with the new values specified within. If you are doing a PUT operation against a single-feature URL, this element is not required as the filter will be inferred from the URL itself.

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

A DELETE request has no XML envelope, it takes a `filter` parameter which is the FDO filter that will determine which features will be deleted. If you are doing a DELETE against a single-feature URL, no `filter` parameter is required as it will be inferred from the given URL.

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

## Optional GET request parameters

* **width**: Specifies the width of the image to be rendered. The default if not specified is **300**
* **height**: Specifies the height of the image to be rendered. The default if not specified is **200**
* **dpi**: Specifies the DPI of the image to be rendered. The default if not specified is **96**
* **scale**: Specifies the scale of the image to be rendered. Overrides the **ViewScale** configuration value if specified.

# Template Adapter Options

The Template adapter provides a user-defined representation of published spatial data. Users define their representation through templates that will be rendered by the [Smarty Template Engine](http://www.smarty.net). The Template adapter only supports GET operations.

## GET Method Options

 * **MimeType**: The mime type of the templated content. You must specify a mime type to ensure that client applications will correctly interpret and handle your templated content.
 * **TransformTo**: Specifies the code of the Coordinate System to transform the geometry of each feature to
 * **Templates**: Specifies the path to the 4 templates used to display the various possible outputs of a template representation. All paths specified are relative to the location of the restcfg.json:
   * **Single**: The path to the template file to use for displaying individual features
   * **Many**: The path to the template file to use for displaying multiple features
   * **None**: The path to the template file to use for displaying a message when individual feature access or a multiple feature query returns no matching features
   * **Error**: The path to the template file to use for displaying any exception thrown during querying or output processing

## Template Design

Users must define 4 templates to handle the various possible outputs of a template representation:

 * Many: The template to show for multiple features
 * Single: The template to show for a single feature
 * None: The template to show when an individual feature access or multiple feature query returns no matching features
 * Error: The template to show when an exception occurs during querying or output processing

### Smarty template basics

### "Many" template notes

The many template is provided the following variables:

 * `$model` which is a forward-only iterator with the following methods:
   * `Next()`: Advances the iterator to the next feature
   * `Current()`: Returns the current feature. See the "Single" template notes for the API provided by this feature.
 * `$currentPage` which returns the current page number. This is based on the value of the `page` request parameter. Use this variable in conjunction with `$maxPages` to build "Previous" and "Next' page links in your "many" template.
 * `$maxPages` which returns the maximum number of pages. This returns -1 for un-bounded and paginated result sets. Use this variable in conjunction with `$maxPages` to build "Previous" and "Next' page links in your "many" template.

The expected pattern of a many template is as follows:

```
<header content before iterating the features>
{while $model->Next()}
{assign var=feature value=$model->Current()}
<output content for $feature>
{/while}
<footer content>
```

### "Single" template notes

The single template is provided the following variables:

 * `$model` which represents the feature. Feature properties are accessed by `$model->PROPERTY_NAME` notation. No null property value checking is required. Null property values are automatically coerced into empty strings. In addition to property access, the `$model` variable provides the following methods:
   * `DateTimeAsType($propertyName, $formatterName)`: Outputs the DateTime property using the name of the given DateTime formatter. The following DateTime formatters are available:
      * `DateDefault`: Outputs the result of MgDateTime::ToString(). This is the default format used if using the `$model->DATETIME_PROPERTY_NAME` expression.
      * `DateDMY`: Outputs the MgDateTime property in `dd/mm/yyyy` format
      * `DateMDY`: Outputs the MgDateTime property in `mm/dd/yyyy` format
      * `DateISO9601`: Outputs the MgDateTime property in `yyyy-mm-dd` format
      * `DateDMYFull`: Outputs the MgDateTime property in `dd/mm/yyyy hh:mm:ss` format
      * `DateMDYFull`: Outputs the MgDateTime property in `mm/dd/yyyy hh:mm:ss` format
      * `DateISO9601Full`: Outputs the MgDateTime property in `yyyy-mm-dd hh:mm:ss` format
      * `DateAtom`: Outputs the MgDateTime property in `yyyy-mm-ddThh:mm:ssZ` format. Suitable for use in Atom feeds.
  * `GeometryAsType($geometryName, $formatterName)`: Outputs the geometry value using the name of the given geometry formatter. The following Geometry formatters are available:
      * `GeomWKT`: Outputs the Geometry in Well-Known Text (WKT) format. This is the default formatter used if using the `$model->GEOMETRY_PROPERTY_NAME` expression
      * `GeomKML`: Outputs the Geometry as a fragment of KML. The template author is still responsible for authoring the surrounding KML content.
      * `GeomRSSSimple`: Outputs the Geometry as a simple GeoRSS geometry fragment. The template author is still responsible for authoring the surrounding RSS content.
      * `GeomRSSGml`:  Outputs the Geometry as a GeoRSS GML fragment. The template author is still responsible for authoring the surrounding RSS content.
      * `GeomGml`: Outputs the Geometry as a GML fragment. The template author is still responsible for authoring the surrounding GML content.
 * `$related` which represents a collection of iterators of related features. The `$related` variable provides the following methods:
    * `GetRelation($relationName)` returns a feature iterator for the given relation. This feature iterator has the same API as the `$model` iterator in the "Many" template. See **Related data for "Single" templates** below for more information.

If none of the above date and geometry formatters satisfy your templating requirements, you can write your own date and geometry formatters. See [Extending the data publishing capabilities](Extending-the-data-publishing-capabilities) for more details.

### Related data for "Single" templates

Relations are defined, through the `Relations` component of the method configuration. Each relation is keyed by name and requires the following information:

 * **Source**: The Feature Source and Feature Class where the related data exists
 * **KeyMap**: Defines the mapping of the source identity property with the property of the feature class defined above.

For example, a "Single" template for a property feature may want to pull in related assessments for that property, the configuration to allow for related assessments to be shown would looks something like this:

```
"GET": {
    ...
    "Templates": { ... },
    "Relations": {
        "Assessments": {
            "Source": {
                "FeatureSource": "Library://Data/AssessmentsDB.FeatureSource",
                "FeatureClass": "dbo:Assessments"
            },
            "KeyMap": {
                "AssessmentID": "ID"
            }
        }
    }
}
```

Where `AssessmentID` is the "foreign key" property in your configured Feature Class, and `ID` is the same property in your related Feature Class.

Once such a relationship is set up, you can access related data through the `$related` variable like so:

```
<output properties of $model>
{assign var=assessments value=$related->GetRelation("Assessments")}
{while $assessments->Next()}
{assign var=asmnt value=$assessments->Current()}
<output properties of $asmnt>
{/while}
```

### "None" template notes

The none template is provided with the following variables:

 * `$single`: Which represents whether this view was shown from a single or multiple feature query. This allows you to customize the content of this view for single and multiple feature queries that return no matches.
 * `$ID`: Which represents the ID value which none of the features in the configured data source match. This variable is only defined if `$single` is `true`

### "Error" template notes

The error template is provided with the following variables:

 * `$error`: Which represents the caught exception that occurred during querying or template processing. It contains the following properties:
   * `code`: The exception class name. For MapGuide exceptions, this is the MgException-derived class name in lower case, for regular PHP Exceptions, this is the class name as declared.
   * `message`: The exception message.
   * `stack`: The exception stack trace. For MgException-derived exceptions, this includes the Server and PHP portions of the stack trace.

### Linking to external assets (js/css/etc)

If you wish to include JS and CSS with your HTML templates, or to provide links to static assets for other templates, you cannot put expect such files in the same directory in your templates and expect that they will be loaded properly with relative URLs in `<link>` and/or `<script>` tags.

This is because any URL under `http://servername:port/mapguide/rest/data` is reserved for use by the data publishing framework and any URL parts after that is used to resolve the location of `restcfg.json` and determining the appropriate adapter for handling the given URL.

To solve this problem, a `$helper` variable is injected for all of the template types that provides a `GetAssetPath($relPath)` method. By passing a path to a given asset that is relative to the `/assets` directory of the mapguide-rest root directory, the absolute URL of that asset will be returned.

Consider the following asset structure

```
/assets
    /common
        /css
            bootstrap.css
        /js
            jquery.js
            bootstrap.js
    /sheboygan
        /property
            /css
                style.css
            /js
                many.js
```

To reference these assets in a HTML template, you would provide the following relative paths.

```
<!DOCTYPE html>
<html>
    <head>
        <link rel="stylesheet" href="{$helper->GetAssetPath('common/css/bootstrap.css')}" />
        <link rel="stylesheet" href="{$helper->GetAssetPath('sheboygan/property/css/style.css')}" />
        <script type="text/javascript" src="{$helper->GetAssetPath('common/js/jquery.js')}"></script>
        <script type="text/javascript" src="{$helper->GetAssetPath('common/js/bootstrap.js')}"></script>
        <script type="text/javascript" src="{$helper->GetAssetPath('sheboygan/property/js/many.js')}"></script>
    </head>
    <body>
    </body>
</html>
```