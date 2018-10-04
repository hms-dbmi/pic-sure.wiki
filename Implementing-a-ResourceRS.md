Each type of resource needs its own ResourceRS.  These must implement [`IResourceRS`](https://github.com/hms-dbmi/pic-sure/blob/master/pic-sure-resources/pic-sure-resource-api/src/main/java/edu/harvard/dbmi/avillach/service/IResourceRS.java).

All requests are POSTs that take in a [`QueryRequest`](https://github.com/hms-dbmi/pic-sure/blob/master/pic-sure-resources/pic-sure-resource-api/src/main/java/edu/harvard/dbmi/avillach/domain/QueryRequest.java) object.

If your resource has no equivalent for a particular method, please throw an `UnsupportedOperationException`.

### `/info`
If your resource has no info endpoint, you may construct an info response.  (See [HSAPIResourceRS](https://github.com/hms-dbmi/pic-sure/blob/master/pic-sure-resources/pic-sure-hsapi-resource/src/main/java/edu/harvard/hms/dbmi/avillach/HSAPIResourceRS.java) for an example).  The [`ResourceInfo`](https://github.com/hms-dbmi/pic-sure/blob/master/pic-sure-resources/pic-sure-resource-api/src/main/java/edu/harvard/dbmi/avillach/domain/ResourceInfo.java) object contains a name (of the resource), an ID, and a list of [`QueryFormat`s](https://github.com/hms-dbmi/pic-sure/blob/master/pic-sure-resources/pic-sure-resource-api/src/main/java/edu/harvard/dbmi/avillach/domain/QueryFormat.java).  `QueryFormat` has a name, description, specification, and examples, so the info from your resource or that you construct must fit this format.  The `QueryFormatDeserializer` will label anything that is not name, description, or examples as specification.  Specification is a map and can contain any relevant information specifying the resource.  Examples is an array of maps.  Each map should be an example query to send.  

### `/search`


### `/query`

### `/query/{queryId}/status`

### `/query/{queryId}/result`

### `/query/sync`

