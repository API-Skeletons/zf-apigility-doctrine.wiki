zf-apigility-doctrine Documentation
===================================

Installation of this repository is covered in the [README.md](https://github.com/API-Skeletons/zf-apigility-doctrine/blob/master/README.md).  Authentication will not be addressed here.

This documentation will cover how to use zf-apigility-doctrine.  The principle duty of an API is to serve, save, and delete data.

Serving Data
------------

When data is served it must be authorized.  zf-apigility-doctrine provides a Query Provider for this.  The Query Provider is ran before zf-apigility-doctrine tries to query the data.