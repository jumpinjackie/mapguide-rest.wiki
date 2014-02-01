# Common Adapter Options

The following options below apply to any REST adapter.

## GET Method Options

* **MaxCount**: Applies a limit on the number of features to render in the response for the representation. If a filter would restrict the number of features returned, the value defined here will still override it. 

# FeatureSetXml Adapter Options

The FeatureSetXml adapter provides an XML representation of published spatial data. The XML follows the same FeatureSet XML schema of features returned by the mapagent in MapGuide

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

## GET Method Options

# MapImage Adapter Options

## GET Method Options

# Template Adapter Options

## GET Method Options

## Template Design