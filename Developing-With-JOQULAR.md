# Introduction

There are only a few functions you need to be familiar with to develop with JOQULAR:

1. It all starts with `JOQULAR.enhance`. The `enhance` function enhances whatever JavaScript constructor you wish to be at the root of matchable and searchable classes. Most of the examples in this documentation assume it is Object, but you can make it anything you like. The `enhance` function will optionally enhance primitive object corollaries (Boolean, etc), Array, Set, and Date to support a normalized set of query predicates listed on the JOQULAR Expressions page. Finally, this call is used to configure data storage (currently only pseudo-blobs in IndexedDB).

2. Once you have called `JOQULAR.enhance` any newly created instances and sub-class instances will have available `.joqularMatch`.

3. If you turned indexing on with `enhance`, then `JOQULAR.createIndex(constructor)` will tell JOQULAR to start indexing instances of a given constructor.

4. Once you call `JOQULAR.createIndex` on a constructor, that constructor will have available `.joqularFind`, `.joqularIndex`, `.joqularSave` and `joqularLoad`. If you configure a database with the `enhance` call, the methods `joqularSave` and `joqularLoad` will also be available.

5. For convenience, JOQULAR also provides Period, Time, and Duration classes.

# API

JOQULAR provides a Three Way You Choose API. Almost all functions can return a value synchronously. When an _asynch_ argument is provided as a function with signature _function(err, result) { ... }_, _result_ is what would have been the return value. When **true** is provided for the value of _asynch_, then a Promise is returned that will resolve to what would have been the return value.

##  JOQULAR.enhance(constructor, config)

_.enhance_ re-writes the passed in constructor and returns a new constructor. See the [Internals page](https://github.com/anywhichway/joqular/wiki/JOQULAR-Internals) for more details on this process.

_config_ has the following structure and keys:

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

### enhancePrimitives = true

__enhancePrimitives adds the `lt`, `lte`, `eq`, `gte`, `gt` to the prototype of Boolean, Number, and String. This slightly improves JOQULAR performance since deep inside all primitives are copied to their object corollaries and these methods are added if not present on the instance.

._lt, ._lte, ._gt, ._gte operate as they would for primitives.

.__eq(value) - True if `value!=null && this.valueOf()===value.valueOf()`. This is not the same as this==value for primitives because it compares the object references themselves, i.e. `new Number(1) !== new Number(1)`.

### enhanceArray = true

__enhanceArray adds `eq`, `count`,  `min`, `max`, `sum`, `avg`,'stddev`, `variance`, `intersects`, `disjoint`, `coincident`, `contains`/`includes`, `excludes`, `bsearch` to the Array prototype.

__.eq(value) - True if `value instanceof Array` and all elements in the same order are `eq`.

__.count(type) - Returns number of elements of __type where type is a JavaScript type name. Object primitives are are treated like primitives; unless __type equal `object`. Returns .length if __type==null.

__.min(type [,ignoreEnds]) - Returns the minimum element of type __type. Type defaults to `number` if not specified. If __ignoreEnds is true and a sorted copy of the array has `.length > 2` then the first element is ignored, i.e. the true min is thrown out as an outlier.

__.max(type [,ignoreEnds]) - Similar to __min, but returns maximum.

__.sum(ignoreEnds) - Returns the sum of all elements of type 'number'. If __ignoreEnds is true and a sorted copy of the array has `.length > 2` then the first and last elements are ignored, i.e. the min and max are thrown out.

__.avg(ignoreEnds) - Similar to __.sum but returns the average.

__.stdev(ignoreEnds) - Similar to __.sum but returns the standard deviation.

__.variance(ignoreEnds) - Similar to __.sum but returns the variance.

__.intersects(value), __.disjoint(value), __.coincident(value) - Returns true if the __value has the specified relationship to `this`. __value can be an Array or a Set.

__.contains(value), __.includes(value), __.excludes(value) - Return true if the __value has the specified relationship to `this`. __.contains and __.includes return the same result, they are aliases. Object primitives are coerced down if necessary.

__.bsearch(value [,sorter]) - Returns an array representing the start and end offsets of __value in the array or [] if not found, e.g. [1,2,2,3].bsearch(2) returns [1,3]. If a sorting function, __sorter, is provided, then a copy of the array sorted using __sorter is searched.

### enhanceSet = true

__enhanceSet ensures that the Set prototype is enhanced in the same manner as Array, including the addition of support for __.every, __.some, and __.indexOf. A utility function __.toArray is also added.

__.every(function(item,index) {...}), __.some(function(item,index) {...}) - These behave the same way as their Array counterparts, except the item passed in is the [key, value] pair stored in the set, see [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

__.indexOf(value) - Returns the index of the value in the set.

### enhanceDate = true

__enhanceDate extends the Date prototype with `lt`, `lte`, `eq`, `gte`, `gt`. Each of these can take a percision modifier and also allow comparison to TimeSpans (see TimeSpan documentation below). It also adds `before`, `beforeOrAdjacent`, `after`, `afterOrAdjacent`, `coincident`, `disjoint`, `intersects`.

The precision modifiers are: Period can be: "Y" year, "M" month, "h" hour, "m" minute, "s" second, "ms" millisecond.

__.lt(value, precision) - Returns true if the date is before _value when measured at the provided precision. If __value is a TimeSpan then the date must be before the start of the TimeSpan.

__.lte - Returns true if the date is before or equal to _value when measured at the provided precision. If __value is a TimeSpan then the date must be before the start of the TimeSpan or equal to its start.

__.eq(value, precision) - Dates must be equal at the provided precision. If __value is a TimeSpan, it must be an instant, i.e. start and end at the same time.

__.gte(value, precision) - Similar to __.lte.

__.gt(value, precision) - Similar to __.lt.

__.before, __.beforeOrAdjacent, __.afterOrAdjacent, __.after are all aliased to their counterparts above.

__.coincident(value, precision) - Returns true if `this.eq(value, precision)` or if __value is a TimeSpan, it must start an end at the date with the given precision.

__.disjoint(value, precision) - if __value is a TimeSpan and date is before or after the TimeSpan return true. Or, if _value is not a TimeSpan returns the result of `this.neq(value)`.

__.intersects(value, precision) - Returns true if `this.eq(value, precision)` or if __value is a TimeSpan, date must be between start an end with the given precision.

### index

### datastore

__name - Any string name for the database

__type - Currently the only supported value is "IndexedDB" and it must be provided.

__format

"psuedo-blob" - stores everything as two values in the underlying database, a map of unique ids to objects and the index, at the terminal nodes of which are stored arrays of keys. See the [Internals](https://github.com/anywhichway/joqular/wiki/JOQULAR-Internals) page for more detail.

"objects" (not yet implemented) - stores objects as separate entities in the underlying database and the index as a single entity. This may cause a performance penalty, but it also means the data can be queried using other means and other database services such as replication can be used.

## <instance>.joqularMatch(joqularExpression[,asynch])

Returns `true` if the instance matches the expression, otherwise `false`. Extremely fast, so using `async` is provided only for stylistic consistency.

## JOQULAR.createIndex(constructor [,autoindex,asynch,name])

Re-writes the constructor and returns a new one.

__autoindex - creates the new constructor so that objects are automatically indexed

__asynch - creates a constructor that asynchronously indexes, ignored if __autoindex is false. As a result, it will return null or a Promise of a new object not an actual new instance based on the constructor. Be very careful using this option since it is not normal for constructors to return null or Promises.

__name - REQUIRED if using Internet Explorer. The re-written constructor uses the same name as the __constructor provided as an argument. Internet Explorer does not support the `.name` attribute on functions, so you must provide it.

## <constructor>.joqularFind(joqularExpression [,asynch])

Returns an array of objects as instances of <constructor> that match the joqularExpression.

## <constructor>.joqularIndex(object [,asynch])

Adds the object to the index of <constructor>. The object must either satisfy _object instanceof <constructor>_ or have as its constructor Object, in which case, when it is retrieved from the index it will be done so as an instance of _<constructor>_.

## <constructor>.joqularSave(asynch)

Note that `asynch` is not optional because most databases will either be remote or do not themselves support synchronous save. Passing in a function will result in a callback and return `null`. Passing in true will return a Promise.

## <constructor>.joqularLoad(asynch)

Note that `asynch` is not optional because most databases will either be remote or do not themselves support synchronous load. Passing in a function will result in a callback and return `null`. Passing in true will return a Promise.

## JOQULAR.Duration Constructor

__JOQULAR.Duration(count, period) - Creates an object whose __.valueOf() method returns the number of milliseconds in __count of __period. Period can be: "Y" year, "M" psuedo-month, "D" day, "h" hour, "m" minute, "s" second, "ms" millisecond. If __period is not provided, it defaults to "ms". "Y" is treated as 365.25 days. "M" is treated as 365.25/12.

The constructor is built dynamically to create sub-class instances of the root constructor returned from `JOQULAR.enhance`.

Additional undocumented functionality exists on Duration to supported planned temporal enhancements to JOQULAR.

## JOQULAR.Time Constructor

__JOQULAR.Time(value, precision) - Produces an object that is analogous to a Date with respect to all its methods and adds precision capability. See Date enhancement documentation for details on precision. __value can be in milliseconds or can be an instance of a Date. The __.valueOf() method returns milliseconds so that Time objects can be used easily in mathematical comparisons.

The constructor is built dynamically to create sub-class instances of the root constructor returned from `JOQULAR.enhance`.

## JOQULAR.TimeSpan Constructor

This class provides the ability to reason about time periods with unspecified starts and ends, e.g. -Infinity and Infinity. TimeSpan supports the set predicates __.intersects, __.disjoint, __.coincident and the adjacency predicates __.before, __.adjacentOrBefore, __.adjacentOrAfter, __.after.

__JOQULAR.TimeSpan(startingTime [, endingTime]) - Coerces startingTime and endingTime from milliseconds, Date, or Time into a unified internal form. If __endingTime is not specified it will be set to Infinity. If __startingTime is `null` or `undefined` it will be set to -Infinity.



