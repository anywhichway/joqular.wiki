# General Format

Patterns take the general format:

````
{<key | operator | predicate>:<primitive | deferred | predicate | object>}
````

Here are some examples:



# Special Pattern Operators

|         | Pattern       | Functionality |
|---------|---------------|---------------|
| .       | x             |   Matches objects when the value from the key in the current object provided as a value for `.` matches the current value.|
| ..      | x             |  Matches objects when the value from the key in the parent object provided as a value for `..` matches the current value. |
| /       | x             |  Matches objects when the value from the key in the root object provided as a value for `/` matches the current value. |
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