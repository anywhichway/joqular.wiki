# Introduction

There are only a few functions you need to be familiar with to develop with JOQULAR:

1. It all starts with `JOQULAR.enhance`. The .`enhance` function enhances whatever JavaScript constructor you wish to be at the root of matchable and searchable classes. Most of the examples in this documentation assume it is `Object`, but you can make it anything you like. The `enhance` function will optionally enhance primitive object corollaries (Boolean, etc), Array, Set, and Date to support a normalized set of query predicates listed on the JOQULAR Expressions page. Finally, this call is used to configure data storage (currently only pseudo-blobs in IndexedDB).

2. Once you have called `JOQULAR.enhance` any newly created instances and sub-class instances will have available `.joqularMatch`.

3. If you turned indexing on with `enhance`, then `JOQULAR.createIndex` will tells JOQULAR to start indexing instances of a given constructor.

4. Once you call `JOQULAR.createIndex` on a constructor, that constructor will have available `.joqularFind`, `.joqularIndex`, `.joqularSave` and `joqularLoad`. If you configure a database with the `enhance` call the methods `joqularSave` and `joqularLoad` will also be available.

5. For convenience, JOQULAR also provides Period, Time, and Duration classes.

# API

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


## <instance>.joqularMatch(joqularExpression)

## JOQULAR.createIndex(constructor[,autoindex,asynch,name])

## <constructor>.joqularFind(joqularExpression[,asynch])

## <constructor>.joqularIndex(joqularExpression[,asynch])

## <constructor>.joqularSave(asynch)

Note that `asynch` is not optional because most databases will either be remote or do not themselves support synchronous save. Passing in a function will result in a callback and return `null`. Passing in true will return a Promise.

## <constructor>.joqularLoad(asynch)

Note that `asynch` is not optional because most databases will either be remote or do not themselves support synchronous load. Passing in a function will result in a callback and return `null`. Passing in true will return a Promise.