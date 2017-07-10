isValid can take in a few different parameters:

* `Object` - `Kavie.isValid({})`
* `Kavie Observable` - `Kavie.isValid(ko.observable().extend({ kavie: {} }))`
* `Array<String or Object>` - `Kavie.isValid(["", {}, "", {}])`