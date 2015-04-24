# Introduction

There are only a few functions you need to be familiar with to develop with JOQULAR:

1. It all starts with _JOQULAR.enhance_. The _enhance_ function enhances whatever JavaScript constructor you wish to be at the root of matchable and searchable classes. For simplicity, most of the examples in this documentation assume it is Object, but you can make it anything you like. **NOTE:** If you do make it Object, then data constructed with {} will no longer be an instance of an Object, so be **VERY** careful. The _enhance_ function will optionally enhance primitive object corollaries (Boolean, etc), Array, Set, and Date to support a normalized set of query predicates listed on the JOQULAR Expressions page. Finally, this call is used to configure data storage (currently only pseudo-blobs in IndexedDB).

2. Once you have called _JOQULAR.enhance_ any newly created instances and sub-class instances will have available _.joqularMatch_.

3. If you turned indexing on with _enhance_, then _JOQULAR.createIndex(constructor)_ will tell JOQULAR to start indexing instances of a given constructor.

4. Once you call _JOQULAR.createIndex_ on a constructor, that constructor will have available _.joqularFind_, _.joqularIndex_, _.joqularSave_ and _joqularLoad_. If you configure a database with the _enhance_ call, the methods _joqularSave_ and _joqularLoad_ will also be available.

5. For convenience, JOQULAR also provides, Time, TimeSpan, and Duration classes.

# API

JOQULAR provides a _Three Way You Choose API_. Almost all functions can return a value synchronously. When an _asynch_ argument is provided as a function with signature _function(err, result) { ... }_, _result_ is what would have been the return value. When **true** is provided for the value of _asynch_, then a Promise is returned that will resolve to what would have been the return value.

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

_enhancePrimitives_ adds the _lt_, _lte_, _eq_, _gte_, _gt_ to the prototype of Boolean, Number, and String. This slightly improves JOQULAR performance since deep inside all primitives are copied to their object corollaries and these methods are added if not present on the instance.

_.lt_, _.lte_, _.gt_, _.gte_ operate as they would for primitives with <, <=, >=, >.

_.eq(value)_ - True if _value!=null && this.valueOf()===value.valueOf()_. This is not the same as _this==value_ for primitives because it compares the object references themselves, i.e. _new Number(1) !== new Number(1)_.

### enhanceArray = true

_enhanceArray_ adds _eq_, _count_,  _min_, _max_, _sum_, _avg_,'stddev_, _variance_, _intersects_, _disjoint_, _coincident_, _contains_/_includes_, _excludes_, _bsearch_ to the _Array_ prototype.

_.eq(value)_ - True if _value instanceof _Array_ and all elements in the same order are _eq_.

_.count(type)_ - Returns number of elements of _type where type is a JavaScript type name. Object primitives are are treated like primitives; unless _type equal _object_. Returns .length if _type==null.

_.min(type [,ignoreEnds])_ - Returns the minimum element of type _type_. Type defaults to _number_ if not specified. If _ignoreEnds_ is true and a sorted copy of the array has _.length > 2_ then the first element is ignored, i.e. the true min is thrown out as an outlier.

_.max(type [,ignoreEnds])_ - Similar to _min, but returns maximum.

_.sum(ignoreEnds)_ - Returns the sum of all elements of type 'number'. If _ignoreEnds is true and a sorted copy of the array has _.length > 2_ then the first and last elements are ignored, i.e. the min and max are thrown out.

_.avg(ignoreEnds)_ - Similar to _.sum but returns the average.

_.stdev(ignoreEnds)_ - Similar to _.sum but returns the standard deviation.

_.variance(ignoreEnds)_ - Similar to _.sum but returns the variance.

_.intersects(value)_, _.disjoint(value), _.coincident(value) - Returns **true** if the _value has the specified relationship to _this_. _value can be an Array or a Set.

_.contains(value)_, _.includes(value), _.excludes(value) - Return **true** if the _value has the specified relationship to _this_. _.contains and _.includes return the same result, they are aliases. Object primitives are coerced down if necessary.

_.bsearch(value [, sorter])_ - Returns an array representing the start and end offsets of _value_ in the array or [] if not found, e.g. _[1,2,2,3].bsearch(2) returns [1,3]_. If a sorting function, _sorter_, is provided, then a copy of the array sorted using _sorter_ is searched.

### enhanceSet = true

_enhanceSet_ ensures that the _Set_ prototype is enhanced in the same manner as _Array_, including the addition of support for _every_, _some_, and _indexOf_. A utility function _toArray_ is also added.

_.every(function(item,index) {...})_, _.some(function(item,index) {...})_ - These behave the same way as their _Array_ counterparts, except the item passed in is the _[key, value]_ pair stored in the set, see [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

_.indexOf(value)_ - Returns the index of the value in the set or **-1** if not found.

### enhanceDate = true

_enhanceDate_ extends the _Date_ prototype with _lt_, _lte_, _eq_, _gte_, _gt_. Each of these can take a precision modifier and also allow comparison to TimeSpans (see _TimeSpan_ documentation below). It also adds _before_, _beforeOrAdjacent_, _after_, _afterOrAdjacent_, _coincident_, _disjoint_, _intersects_.

The precision modifiers are: "Y" year, "M" month, "h" hour, "m" minute, "s" second, "ms" millisecond.

_.lt(value,  precision)_ - Returns **true** if the date is before _value_ when measured at the provided precision. _value_ can be a _Date_, _Time_, _TimeSpan_ or integer representing milliseconds. If _value_ is a _TimeSpan_ then the date must be before the start of the TimeSpan.

_.lte(value,  precision)_  - Returns **true** if the date is before or equal to _value when measured at the provided precision. _value_ can be a _Date_, _Time_, _TimeSpan_ or integer representing milliseconds. If _value is a TimeSpan then the date must be before the start of the TimeSpan or equal to its start.

_.eq(value, precision)_ - Dates must be equal at the provided precision. _value_ can be a _Date_, _Time_, _TimeSpan_ or integer representing milliseconds. If _value is a TimeSpan, it must be an instant, i.e. start and end at the same time.

_.gte(value, precision)_ - Similar to _.lte_.

_.gt(value, precision)_- Similar to _.lt.

_.before, _.beforeOrAdjacent_, _.afterOrAdjacent_, _.after_ are all aliased to their counterparts above.

_.coincident(value, precision)_ - Returns true if _this.eq(value, precision)_ or if _value_ is a TimeSpan, _value.startingTime_ and _value.endingTime_ must be equal to the date with the given precision.

_.disjoint(value, precision)_ - Returns **true** if _value_ is a _TimeSpan_ and the date is before _value.startingTime_ or after the _value.endingTime_. Or, if _value_ is not a _TimeSpan_ returns the result of _this.neq(value)_.

_.intersects(value, precision)_ - Returns **true** if _this.eq(value, precision)_ or if _value_ is a _TimeSpan_, returns **true** when the date is between _value.startingTime_ and _value.endingTime_ with the given precision.

### index = true

The constructor returned from _ehance_  will include the methods _joqularFind_ and _joqularIndex__. **NOTE:** Additionally, regardless of the configuration parameters _ehancePrimitives_,  _enhanceArray_, _enhanceDate_ will be set to **true**.

### datastore

_name_ - Any string name for the database.

_type_ - Currently the only supported value is "IndexedDB" and it must be provided.

_format = "psuedo-blob"_ - stores everything as two values in the underlying database, a map of unique ids to objects and the index, at the terminal nodes of which are stored arrays of keys. See the [Internals](https://github.com/anywhichway/joqular/wiki/JOQULAR-Internals) page for more detail.

_format = "objects"_  **(not yet implemented)** - stores objects as separate entities in the underlying database and the index as a single entity. This may cause a performance penalty, but it also means the data can be queried using other means and other database services such as replication can be used.

## <instance>.joqularMatch(joqularExpression[,asynch])

Returns _true_ if the instance matches the expression, otherwise _false_. Extremely fast, so using _async_ is provided only for stylistic consistency.

## JOQULAR.createIndex(constructor [,autoindex,asynch,name])

Re-writes the constructor and returns a new one.

_autoindex_ - creates the new constructor so that objects are automatically indexed

_asynch_ - creates a constructor that asynchronously indexes, ignored if _autoindex is false. As a result, it will return null or a _Promise_ of a new object not an actual new instance based on the constructor. **Be very careful using this option since it is not normal for constructors to return null or Promises**.

_name_ - **REQUIRED if using Internet Explorer**. The re-written constructor uses the same name as the _constructor_ provided as an argument. Internet Explorer does not support the _.name_ attribute on functions, so you must provide it.

## <constructor>.joqularFind(joqularExpression [,waitOrAsynch])

Returns an array of objects as instances of _<constructor>_ that match the _joqularExpression_. If _waitOrAsynch_ is a _number_ it will wait the given amount of time for running index operations to complete and then return synchronously. If  _waitOrAsynch_ is a _function_, it will be called when running indexing operations have complete and the search is complete. If  _waitOrAsynch_  is **true**, a _Promise_ will be returned that will resolve when current indexing operations and the search have completed. _.joqularFind_ is usually fast enough you don’t need to use the _asynch_ flag.

## <constructor>.joqularIndex(object [,asynch])

Adds the object to the index of _<constructor>_. The object must either satisfy _object instanceof <constructor>_ or have as its constructor _Object_, in which case, when it is retrieved from the index it will be as an instance of _<constructor>_. Indexing is very fast and only partial in nature. It is ultimately completed when the first query tries to access the terminal value node of an index. Hence, you can, and we suggest, avoid using the _asynch_ option, your code will be easier to read.

## <constructor>.joqularSave(waitOrAsynch)

Passing in a number will wait the given milliseconds and then return the number of records saved, or *-1* if there was timeout. Passing in a function will result in a callback and return *null*. Passing in true will return a _Promise_. The callback will get or the _Promise_ will resolve with the record count.

## <constructor>.joqularLoad(waitOrAsynch)

Passing in a number will wait the given milliseconds and then return the number of records saved, or *-1* if there was timeout. Passing in a function will result in a callback and return *null*. Passing in true will return a _Promise_. The callback will get or the _Promise_ will resolve with the record count.

## JOQULAR.Duration Constructor

_JOQULAR.Duration(count, period) - Creates an object whose _.valueOf() method returns the number of milliseconds in _count of _period. Period can be: "Y" year, "M" psuedo-month, "D" day, "h" hour, "m" minute, "s" second, "ms" millisecond. If _period is not provided, it defaults to "ms". "Y" is treated as 365.25 days. "M" is treated as 365.25/12.

The constructor is built dynamically to create sub-class instances of the root constructor returned from _JOQULAR.enhance_.

Additional undocumented functionality exists on Duration to supported planned temporal enhancements to JOQULAR.

## JOQULAR.Time Constructor

_JOQULAR.Time(value, precision)_ - Produces an object that is analogous to a _Date_ with respect to all its methods and adds precision capability. See the _Date_ enhancement documentation above for details on precision. _value_ can be in milliseconds or can be an instance of a _Date_ or _Time_. The _.valueOf() method returns milliseconds so that _Time_ objects can be used easily in mathematical comparisons.

The constructor is built dynamically to create sub-class instances of the root constructor returned from _JOQULAR.enhance_.

## JOQULAR.TimeSpan Constructor

This class provides the ability to reason about time periods with unspecified starts and ends, e.g. -Infinity and Infinity. TimeSpan supports the set predicates _intersects_, _disjoint_, _coincident_ and the adjacency predicates _before_, _adjacentOrBefore_, _adjacentOrAfter_, _after_.

_JOQULAR.TimeSpan(startingTime [, endingTime]) - Coerces _startingTime_ and _endingTime_ from _milliseconds_, _Date_, or _Time_ into a unified internal form. If _endingTime_ is not specified it will be set to _Infinity_. If _startingTime_ is _null_ or _undefined_ it will be set to _-Infinity_.

