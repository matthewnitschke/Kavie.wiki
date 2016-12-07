Sections in kavie are ways to validate different parts of a view model.

```javascript
self.value = ko.observable().extend({
  kavie:{
    required: true,
    section: "basicInfo" // assign a kavieObservable to a section
  }
});

self.valueTwo = ko.observable().extend({
    kavie: {
      required: true,
      section: "basicInfo" // assign a kavieObservable to the same section
    }
});

// some other observable in the same viewmodel
self.otherValue = ko.observable().extend({
  kavie: {
    required: true
  }
})

// validates all observables in the basicInfo section
// it will not validate the "otherValue" observable as it is not in the basicInfo section
self.isSectionValid("basicInfo"); 
```

## Variable Validation
Sections have an ability to dynamiclly turn on and off their validation. This can be helpful when validating against optional areas of a form but when enabled still want the entire form to be filled out. In this example the kavie section will only be validated if the boolean observable validate is true

```javascript
self.value = ko.observable().extend({
  kavie:{
    section: "dynamicSection"
  }
});

self.validate = ko.observable(true);
Kavie.addVariableValidation("dynamicSection", self.validate);

self.submit = function(){
  // note the use of isSectionValid in this example
  // this method must be used if using variable validation
  if (Kavie.isSectionValid("dynamicSection") { 
    console.log("All Good!");
  }
}
```
## Section Children
If you want to chain sections together you can do that as well

```javascript
self.value = ko.observalbe().extend({
  kavie: {
    section: "parent"
  }
});

self.value2 = ko.observalbe().extend({
  kavie: {
    section: "child"
  }
});

Kavie.addSectionChild("parent", "child");

self.submit = function(){
  if (Kavie.isSectionValid("parent") { 
    // both parent and child are valid
    console.log("All Good!");
  }
}
```