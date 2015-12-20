Documentation
===================================

Installation of this repository is covered in the [README.md](https://github.com/API-Skeletons/zf-apigility-doctrine/blob/master/README.md).  Authentication will not be addressed here.

This documentation will cover how to use zf-apigility-doctrine.  The principle duty of an API is to serve, save, and delete data.

Serving Data
------------

When data is served it must be authorized.  zf-apigility-doctrine provides a [QueryProvider](QueryProvider) for this.  The [QueryProvider](QueryProvider) is ran before zf-apigility-doctrine tries to query the data.

Create Data
-----------

Query Create Filters are used to prep the database for the creation of new data.

Update Data
-----------

Before you can update data you need to filter the query builder so only authorized data can be found to be updated.  This is done with a [QueryProvider](QueryProvider).

Delete Data
-----------

Much like Update Data the [QueryProvider](QueryProvider) filters for data which is allowed to be deleted.