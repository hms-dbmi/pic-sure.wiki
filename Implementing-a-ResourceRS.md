Each type of resource needs its own ResourceRS.  These must implement [`IResourceRS`](https://github.com/hms-dbmi/pic-sure/blob/master/pic-sure-resources/pic-sure-resource-api/src/main/java/edu/harvard/dbmi/avillach/service/IResourceRS.java).

All requests are POSTs that take in a [`QueryRequest`](https://github.com/hms-dbmi/pic-sure/blob/master/pic-sure-resources/pic-sure-resource-api/src/main/java/edu/harvard/dbmi/avillach/domain/QueryRequest.java) object.

If your resource has no equivalent for a particular method, please throw an `UnsupportedOperationException`.

`/info`

`/search`

`/query`

`/query/{queryId}/status`

`/query/{queryId}/result`

`/query/sync`

