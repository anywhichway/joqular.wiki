# Introduction

The standard JOQULAR (JavaScript Object Query Language Representation) release is:

1) A means for expressing serializable data queries in JSON, this includes expressing predicate function calls like `has`, `intersects` or `isNaN`. All keys in JSON objects become either references to values, references to nested objects, or references to predicates. By declaring functions on prototypes as predicates, the language is almost infinitely extendable, e.g. using {has: <value>} is legal for Sets by default but becomes legal for Arrays with just one line of code, e.g.

````
(Array.protoype.has = function(value) { return this.indexOf(value)>=0; }).predicate = true;
````

2) A library that implements the ability to match in memory JavaScript objects, e.g.

````
this.joqularMatch({name: {match: /S*/g, age: {gt: 24}}) // returns a true if name starts with S and age > 24
````

3) A library that implements a high speed, indexed, in-memory database of JavaScript objects that is always up to date with the current state of the objects, e.g.

````
var o1 = {pairs: [[1,2],[3,4],[5,6]]};
var o2 = {pairs: [[3,4],[5,6],[1,2]]};
var o3 = {pairs: [[3,4],[5,6],[7,8]]};
Object.find({pairs: {contains: [1,2]}}) // returns [o1,o2]
````

Depending on the disbursement and ordering of data, querying this database can be 5x to 10x or more faster than linear searches. Adding instances of any class to the database is far easier than creating and maintaining your own indexing mechanism. It is done with one call, e.g.

````
MyClass = JOQULAR.createIndex(MyClass); // future instances of MyClass will now be searchable using MyClass.joqularFind
````

## History

The basic classes that implement JOQULAR were at the core of a multi-database query engine used by AnyWhichWay on client projects. This engine has the ability to query and update Google Cloud Datastore, Quickbase, Elastic Search, and some Amazon AWS services using the same expression language. We did not feel the entire engine was at a quality level it could be released; so we extracted the best parts and are making them available separately. JOQULAR is the first and most broad reaching. The second is RIJS, pronounced "Regis", (Relational Referential Integrity For JavaScript) which we plan to release in June.

## Design Philosophy

The intent is to keep the libary modular, light weight and approachable. Hence:

1. Standard Javascript syntax and semantics are leveraged and a specialized parser is not required. All expressions are represented as JSON with a few additional reserved words for keys, e.g. `gt`, `gte`, etc.
2. The libraries have no external dependencies.
3. Extending JOQULAR does not require knowledge of or access to the source code.

## Documentation Approach

The following sections of documentation are provided:

1. An overview of JOQULAR expressions
2. How to use joqularMatch, joqularFind, and their supporting functions like createIndex and joqularIndex.
3. A description of the in-memory database internals

## License

The language expression, to the degree that it can be copyrighted, is provided under the Creative Commons License.

The library code is provided under the GPL 3 License.
