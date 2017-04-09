# Deactivate
You can also deactivate kavie after isValid()

```javascript
Kavie.deactivate(self); // will deactivate the entire viewModel
Kavie.deactivateSection("basicInfo"); // will deactivate just the basicInfo section
```


# Reset
You might want to set Kavie to its initial state. To do this simply call
```javascript
Kavie.reset()
```
this simply clears out all of kavie's saved sections