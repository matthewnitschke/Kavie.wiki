#Async Validation

As of v1.1 kavie supports async validation

You can create async validation rules as follows

```javascript
Kavie.validatorFunctions.asyncValidator = {
    async: true, // tells kavie this is async
    validator: function(propVal, eleVal, callback) {
        setTimeout(function(){
            if (propVal == ""){
                callback(true);
            } else {
                callback(false);
            }
        }, 1000);
    }
}
```

Attach the validation function to observables just like you would any other validator

```javascript
self.value = ko.observable().extend({
    kavie: {
        asyncValidator: true
    }
})
```

Then validate like this
```javascript
self.submit = function(){
    Kavie.isValidAsync(self).then(function(isValid){
        if (isValid){
            console.log("All Good!"); 
        } else {
            console.log("Uh oh!");
        }
    });
}
```

# Important nuances
Kavie.isValidAsync() **does NOT** validate non async functions. To validate both async and sync functions you will something like this

```javascript
self.submit = function(){
    Kavie.isValidAsync(self).then(function(isValid){
        var asyncValid = isValid;
        if (Kavie.isValid(self) && asyncValid){
            console.log("All Good!");
        }
    });
}
```
