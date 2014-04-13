The data publishing component of mapguide-rest offers the following extension points.

* Custom REST Adapter
* Custom Geometry formatter
* Custom Date formatter

Each one is described in more detail below

# Custom REST Adapter

To support custom representations of your configured data source, you can either design your own templates for use with the template adapter, or create your own adapter derived from `MgRestAdapter` or `MgFeatureRestAdapter` and override the necessary methods. 

`MgFeatureRestAdapter` inherits from `MgRestAdapter` and simplifies most of the feature query plumbing meaning most of your implementation work is handling the various stages of `MgReader` output:

 * Outputting any content before `MgReader` iteration
 * Determining if `MgReader` iteration should continue (eg. A MaxCount has been applied on the result and we've iterated up to this number)
 * Outputting any content on the current feature of the `MgReader`
 * Outputting any content after `MgReader` iteration

If you require more fine-grained control, then it is best to inherit from `MgRestAdapter` instead.

In order to support automatic API documentation for your adapter, your adapter must also provide a static `GetDocumentor` method that returns an instance of `IAdapterDocumentor`. For simplicity, you can inherit from `MgFeatureRestAdapterDocumentor` which will document request parameters common to all adapters. If your adapter supports additional request parameters for certain methods, override the `GetAdditionalParameters` method and supply your additional request parameters to be documented.

To make this new adapter known to mapguide-rest and your configuration files, edit index.php, require your adapter implementation source and add a line to register your new adapter into the DI container.

```
require_once "path/to/myrestadapter.php";
...
$app->container->MyAdapterName = function() use ($app) {
    return new MyRestAdapter($app, 
                             $app->container->MgSiteConnection,
                             $app->container->FeatureSource,
                             $app->container->FeatureClass, 
                             $app->container->AdapterConfig,
                             $app->container->ConfigPath);
});
$app->container->MyAdapterNameDoc = function() use ($app) {
    return MyRestAdapter::GetDocumentor();
};
```

You can now instruct your configured representation to use this adapter

```
{
    "myextension": {
        "Adapter": "MyAdapterName",
        "Methods": {
            ... method-specific configuration options ...
        }
    }
}
```

For an example of a simple read-only REST adapter, check out the source for the [CSV adapter](https://github.com/jumpinjackie/mapguide-rest/blob/master/app/adapters/csvadapter.php)

# Custom Session ID extraction for your adapter

For adapters like the Feature XML adapter, session ids passed via the normal query string or form parameters for `POST` and `PUT` methods are not recognised as these methods only accept XML envelopes for input requests. As such if you want to pass a session ID, you specify the session ID in the actual XML envelope.

The adapter/controller infrastructure by default does not recognise session IDs that are not in a URL path, query string or form parameter. If your custom adapter is expecting session IDs from a different place, you can implement a class that either extends from `MgSessionIDExtractor` or implements `ISessionIDExtractor` and register this class into the DI container using the name of **YourAdapterName**_SessionID_

```
class MyAdapterNameSessionIDExtractor extends MgSessionIDExtractor {
    public function TryGetSessionId($app, $method) {
        //Implement your custom session ID extraction logic.
        //return null if you can't find the session ID in the expected location
    }
}
```

```
$app->container->MyAdapterNameSessionID = function() use ($app) {
    return new MyAdapterNameSessionIDExtractor();
};
```

The adapter will automatically check if such a session ID extractor exists during request processing and will use it to perform the custom session ID extraction logic.

The Feature XML adapter implements such an extractor to allow you to pass session IDs in the XML envelope for `POST` or `PUT` requests, negating the need to pass in MapGuide user credentials with the request

# Custom Geometry formatter

By default, output of any geometry property of a model in a template (via the template adapter) will use the WKT representation of the geometry.

ie. `{$model->Geometry}` will output its WKT text.

You can choose a format for the geometry by using the GeometryAsType() helper method

`{$model->GeometryAsType("Geometry", "GeomGeoJSON")}`

The above `{$model->Geometry}` expression is equivalent to `{$model->GeometryAsType("Geometry", "GeomWKT")}`

Out of the box, the following formatters are provided:

* GeomWKT
* GeomKML
* GeomGml
* GeomRSSSimple
* GeomRSSGml

If you desire a custom format, you can write your own by creating a class that derives from MgGeometryOutputFormatter and overriding the `OutputGeom($geom)` method and implement the necessary logic to output your content given the input `MgGeometry` instance. 

To make this custom formatter known to mapguide-rest and any templates, register it with the DI container just like you would with a custom adapter

```
require_once "path/to/mycustomformatter.php";
...
$app->container->GeomCustom = function() {
    return new MyCustomGeomFormatter();
};
```

Then from the template, calling GeometryAsType and passing in the name of your custom formatter will use that registered formatter to output the geometry representation into the template

`{$model->GeometryAsType("Geometry", "GeomCustom")}`

# Custom Date formatter

By default, output of any DateTime property of a model in a template (via the template adapter) will use the FDO string representation of the geometry.

ie. `{$model->DateProperty}` will output the FDO string representation of the DateTime

You can choose a format for the geometry by using the DateTimeAsType() helper method

`{$model->DateTimeAsType("DateProperty", "DateISO9601")}`

The above `{$model->DateProperty}` expression is equivalent to `{$model->DateTimeAsType("DateProperty", "DateDefault")}`

Out of the box, the following formatters are provided:

* DateDefault
* DateDMY
* DateMDY
* DateISO9601
* DateDMYFull
* DateMDYFull
* DateISO9601Full
* DateAtom

If you desire a custom format, you can write your own by creating a class that derives from MgDateTimeOutputFormatter and overriding the `OutputDateTime($dateTime)` method and implement the necessary logic to output your content given the input `MgDateTime` instance. 

To make this custom formatter known to mapguide-rest and any templates, register it with the DI container just like you would with a custom adapter

```
require_once "path/to/mycustomdateformatter.php";
...
$app->container->DateCustom = function() {
    return new MyCustomDateFormatter();
};
```

Then from the template, calling GeometryAsType and passing in the name of your custom formatter will use that registered formatter to output the geometry representation into the template

`{$model->DateTimeAsType("DateProperty", "DateCustom")}`