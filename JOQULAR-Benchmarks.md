# Platform

Processor: Intel(R) Core(TM) i7-4510U CPU @2.00Ghz
RAM: 8.00GB
Operating System: 64-bit Windows 8
Browser: Chrome Version 42.0.2311.90 m

# Test Object

````
function TestObject(id) {
   this.id = id;
}
````

# Sample Description

100,000 objects
id values dispersed randomly between 1 and 100

# Results

Storage Name
Create Index Find Persist
{id: 50}
{id: {lt: 50}}
{id: {gt: 50}}


