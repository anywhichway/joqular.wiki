# General Format

Patterns take the general format:

````
<pattern> = {<key>: {<key | operator | predicate>:<primitive | deferred | predicate | object>},[...<pattern>]}
````

Most patterns can be serialized. Those that can't are ones that you pass functions into, e.g. some, every, forall, exists, etc.

Here are some examples:

````
// everyone named Joe
{name: 'Joe'} 

// everyone named Joe
{name: {eq: 'Joe'}} 

// all adult women
{age: {gte: 18}, gender: 'female'}} 

// adult women Bainbridge Island and downtown Seattle
{age: {gte: 18}, gender: 'female', address: {zipcode: {in: [98110,98101]}}}} 

// all grandsons named the same as their grandfather
{father: {father: {name: {'/': 'name'}}}} 

// all partners who are partnered with the same gender
{partner1: {gender: {'..partner2': 'gender'}}}

// all partners who are not partnered with the same gender
{partner1: {gender: {neq: {'..partner2': 'gender'}}}} 

// Joe's children, if any are sick
{name: 'Joe', {children: {some: function(child) { return child.isSick; }}}} 

// Joe's children, if all are sick
{name: 'Joe', {children: {every: function(child) { return child.isSick; }}}} 

// [], unless all females are Jo
{gender: 'female', {forall: function(object) { return object.name==='Jo'; }}} 

// all females if any are Jo
{gender: 'female', {exists: function(object) { return object.name==='Jo'; }}} 

// anyone named Joe or Jo
{name: {soundex: 'Joe'}} 

// anyone who is under 21 and a authroized, i.e. a volunteer 
function authorized() { return this.volunteer }.predicate=true;
{age: {lt: 21}, {$: authorized}}} 

````

# Special Pattern Operators

|         | Pattern       | Functionality |
|---------|---------------|---------------|
| .       | x             |   Matches objects when the value from the key in the current object provided as a value for `.` matches the current value.|
| ..      | x             |  Matches objects when the value from the key in the parent object provided as a value for `..` matches the current value. |
| ..<childkey>      | x             |  Matches objects when the value from the key in the parent objects child provided as a value for `..` matches the current value. |
| /       | x             |  Matches objects when the value from the key in the root object provided as a value for `/` matches the current value. |
| /<childkey>       | x             |  Matches objects when the value from the key in the root objects child provided as a value for `/` matches the current value. |
| $       | x             |  Matches objects when the function provided as as the key is invoked with the object at the `this` reference returns true. |
| @       | Reserved      |  Reserved for future implementation of temporal logic. |
| #       | Reserved      |  Reserved for future implementation of version logic. |
| forall  | x             |  Matches all objects associated with key if function associated with key returns true for all objects. |
| exists  | x             |  Matches all objects associated with key if function associated with key returns true for any object. |

# Supported Operators/Predicates

|            | Boolean | Number | String | Object | Array   | Set     | Date | Period | Time | Duration |
|------------|---------|--------|--------|--------|---------|---------|------|--------|------|----------|
| lt         | x       | x      | x      |        |         |         | x    |        | x    |          |
| lte        | x       | x      | x      |        |         |         | x    |        | x    |          |
| eq         | x       | x      | x      | x      | x       | x       | x    | x      | x    | x        |
| neq        | x       | x      | x      | x      | x       | x       | x    | x      | x    | x        |
| gte        | x       | x      | x      |        |         |         | x    |        | x    |          |
| gte        | x       | x      | x      |        |         |         | x    |        | x    |          |
| in         | x       | x      | x      | x      | x       | x       | x    | x      | x    | x        |
| nin        | x       | x      | x      | x      | x       | x       | x    | x      | x    | x        |
| match      |         |        | x      |        |         |         |      |        |      |          |
| soundex    |         |        | x      |        |         |         |      |        |      |          |
| position   |         |        |        |        | x       | x       |      |        |      |          |
| contains   |         |        |        |        | x (has) | x (has) |      | x      |      | x        |
| excludes   |         |        |        |        | x       | x       |      | x      |      | x        |
| intersects |         |        |        |        | x       | x       |      | x      |      | x        |
| disjoint   |         |        |        |        | x       | x       |      | x      |      | x        |
| coincident |         |        |        |        | x       | x       |      | x      |      | x        |
| before     |         |        |        |        | x       | x       |      | x      |      | x        |
| after      |         |        |        |        | x       | x       |      | x      |      | x        |
| between    |         |        |        |        | x       | x       |      | x      |      | x        |
| touches    |         |        |        |        | x       | x       |      | x      |      |          |
| every      |         |        |        |        | x       | x       |      |        |      |          |
| some       |         |        |        |        | x       | x       |      |        |      |          |
| startsWith |         |        |        |        | x       | x       |      | x      |      | x        |
| endsWith   |         |        |        |        | x       | x       |      | x      |      | x        |
| hasCount   |         |        |        |        |         |         |      |        |      |          |
| hasTotal   |         |        |        |        |         |         |      |        |      |          |
| hasAvg     |         |        |        |        | x       | x       |      |        |      |          |
| hasMin     |         |        |        |        | x       | x       |      |        |      |          |
| hasMax     |         |        |        |        | x       | x       |      |        |      |          |
| hasStdDev  |         |        |        |        | x       | x       |      |        |      |          |
| hasVar     |         |        |        |        | x       | x       |      |        |      |          |