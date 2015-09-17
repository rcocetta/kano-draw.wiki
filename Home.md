Welcome to the r.cocetta/ kano-draw wiki!

# Ho to validate steps:

Rules is an array of either `string` or `object`

If an element is a string it'll be considered a regex, if it's an object it'll be validated depending on the type. For the moment we only have `type: function` which will contain a `function` which can receive a string representing the line that it's validating. 

```
steps: [
    {
     ...
     rules: [
         '^for*.'
     ]
    },
    {
     ...
     rules: [
         { 
           "type": "function" 
           "fn"  : "function (str) {return str.length===3;}"
         }
     ]
    },
    {
     ...
     rules: [
         { 
           "type": "function" 
           "fn"  : "function (str) {return str.length===3;}"
         }
     ]
    },

]
```