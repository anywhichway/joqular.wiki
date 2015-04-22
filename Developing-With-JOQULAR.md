# Introduction

There are only a few functions you need to be familiar with to develop with JOQULAR:

1. It all starts with `JOQULAR.enhance`. The .`enhance` function enhances whatever JavaScript constructor you wish to be at the root of matchable and searchable classes. Most of the examples in this documentation assume it is `Object`, but you can make it anything you like. The `enhance` function will optionally enhance primitive object corollaries (Boolean, etc), Array, Set, and Date to support a normalized set of query predicates listed on the JOQULAR Expressions page. Finally, this call is used to configure data storage (currently only pseudo-blobs in IndexedDB).

2. Once you have called `JOQULAR.enhance` any newly created instances and sub-class instances will have available `.joqularMatch`.

3. If you turned indexing on with `enhance`, then `JOQULAR.createIndex` will tells JOQULAR to start indexing instances of a given constructor.

4. Once you call `JOQULAR.createIndex` on a constructor, that constructor will have available `.joqularFind`, `.joqularIndex`, `.joqularSave` and `joqularLoad`. If you configure a database with the `enhance` call the methods `joqularSave` and `joqularLoad` will also be available.

5. For convenience, JOQULAR also provides Period, Time, and Duration classes.

# API

JOQULAR provides a Three Way You Choose API. Almost all functions can return a value synchronously. When an __asynch argument is provided as a function with signature `function(err,result) { ... }`, __result is what would have been the return value. When `true` is provided for the value of __asynch, then a Promise is returned that will resolve to what would have been the return value.

##  JOQULAR.enhance(constructor,config)

`.enhance` re-writes the passed in constructor and returns a new constructor. See the internals page for more details on this process.

`config` has the following structure and keys:

````
{
enhancePrimitives: true | false,
enhanceArray: true | false,
enhanceSet: true | false,
enhanceDate: true | false,
index: true | false,
datastore: {
   name: <string>,
   type: "IndexedBD", (only value currently supported)
   format: "psuedo-blob" (only value currently supported)
}
````

### enhancePrimitives

### enhanceArray

### enhanceSet

### enhanceDate

### index

### datastore

#### name

#### type

#### format

__psuedo-blob - stores everything as two values in the underlying database, a map of unique ids to objects and the index, at the terminal nodes of which are stored arrays of keys. See the Internals page for more detail.

__objects (not yet implemented) - stores objects as separate entities in the underlying database and the index as a single entity. This may cause a performance penalty, but it also means the data can be queried using other means and other database services such as replication can be used.

## <instance>.joqularMatch(joqularExpression[,asynch])

Returns `true` if the instance matches the expression, otherwise `false`. Extremely fast, so using `async` is provided only for stylistic consistency.

## JOQULAR.createIndex(constructor[,autoindex,asynch,name])

Re-writes the constructor and returns a new one.

__autoindex - creates the new constructor so that objects are automatically indexed

__asynch - creates a constructor that asynchronously indexes, ignored if __autoindx is false. As a result, it will return null or a Promise of a new object not an actuall new instance based on the constructor. Be very careful using this option.

__name - REQUIRED if using Internet Explorer. The re-written constructor uses the same name as the __constructor provided as an argument. Internet Explorer does not support the `.name` attribute on functions, so you must provide it.

## <constructor>.joqularFind(joqularExpression[,asynch])

Returns `true` if the instance matches the expression, otherwise `false`. Extremely fast, so using `async` is provided only for stylistic consistency.

## <constructor>.joqularIndex(joqularExpression[,asynch])

## <constructor>.joqularSave(asynch)

Note that `asynch` is not optional because most databases will either be remote or do not themselves support synchronous save. Passing in a function will result in a callback and return `null`. Passing in true will return a Promise.

## <constructor>.joqularLoad(asynch)

Note that `asynch` is not optional because most databases will either be remote or do not themselves support synchronous load. Passing in a function will result in a callback and return `null`. Passing in true will return a Promise.