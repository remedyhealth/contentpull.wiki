# Class: Contentpull
```javascript
new Contentpull(space, accesstoken, config)
```

Creates a new instance of content-pull, which wraps around contentful.js

## Parameters

* `space` **(String)**: The space to read from.
* `accesstoken` **(String)**: The access token provided by contentful.
* `config` **(JSON)**: The configuration object.
* `config.preview` **(Bool)**: Whether or not to use the preview mode, or the default host.
* `config.parsers` **(Object)**: The parser objects that can be overwritten.
* `config.parsers.Space` **(function)**: The space parser. Accepts the space object and the parse instance. Should return the cleaned space object.
* `config.parsers.Entry` **(function)**: The entry parser. Accepts the entry object and the parse instance. Should return the cleaned entry object.
* `config.parsers.Asset` **(function)**: The asset parser. Accepts the asset object and the parse instance. Should return the cleaned asset object.
* `config.parsers.Array` **(function)**: The array parser. Accepts the array object and the parse instance. Should return the cleaned array object.
* `config.parsers.Link` **(function)**: The link parser. Accepts the link object and the parse instance. Should return the cleaned link object.

## Members

* `client` **(CDAClient)**: The contentful client created originally by contentful.js.
    * https://contentful.github.io/contentful.js/contentful/3.3.0/CDAClient.html
* `isPreview` **(Bool)**: Whether or not the client is set up for preview.

## Methods

>**All methods use a `Promise` architecture. Because of this, they will all need to be in the following format:**

>```javascript
// assuming you have already done `var puller = new Contentpull()`...
puller.findEntriesByType('authors', {email: 'test@example.com'}, {order: 'sys.createdAt'}).then(function (authors) {
    // authors can now be accessed
    console.log(authors);
});
```

#### findEntriesByType(contentType, fields, otherParams)

Looks for entries by content type.

* `contentType` **(String)**: The type of content to query.
* `fields` **(JSON)**: The fields to search by using key => value.
* `otherParams` **(JSON)**: Any params that need to override for extra criteria.

#### findEntryByType(contentType, fields, otherParams)

Looks for a specific entry by content type.

* `contentType` **(String)**: The type of content to query.
* `fields` **(JSON)**: The fields to search by using key => value.
* `otherParams` **(JSON)**: Any params that need to override for extra criteria.

#### getAsset(params)

Returns an individual asset.

* `params` **(JSON)**: The params to pass to contentful.

#### getAssetById(id)

Returns an individual asset by id.

* `id` **(String)**: The id.

#### getAssets(params)

Returns a collection of assets.

* `params` **(JSON)**: The params to pass to contentful.

#### getEntries(params)

Returns a collection of entries.

* `params` **(JSON)**: The params to pass to contentful.

#### getEntriesByType(contentType [, params])

Gets entries by a specified content type

* `contentType` **(String)**: The content type to get.
* `params` **(Object)**: Additional params to use.

#### getEntry(params)

Returns an individual entry.

* `params` **(JSON)**: The params to pass to contentful.

#### getEntryById(id)

Returns an individual entry by id.

* `id` **(String)**: The id.

#### getSpace()

Returns the space for the client.
