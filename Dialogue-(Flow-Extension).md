Dialogue is only handled through dialogue nodes inside of flow graphs, but there are external ways of interacting with the system.

A common tool utilized in dialogue systems are conditions and events. Events are easy as you have the output pins for each dialogue option, conditions are a little bit more complicated.

* Conditions are instanced UObjects, allowing you to modify variables per-node, and allows for multiple classes so you can have multiple conditions.