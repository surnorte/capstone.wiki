# Data Interchange Structure

The Client and the Back End will be exchanging JSON objects with the information of the Plate Editor.

## JSON Structure

The general structure will be nested objects, starting with the Plate editor, having as child's each well:

```
Experiment Definitions (Group of Plates)
      Plate Definitions
            Well Definitions
            Well Definitions
            ...
            Well Definitions
      Plate Definitions
            Well Definitions
            Well Definitions
            ...
            Well Definitions
```

```
{
    name:
    description:
    plates: [
        {name:
        labels: [ {name: , value: }, {name: , value: }, ... , {name: , value: }]
        wells: [
             {row: , column: , labels: [{name: , value: }, {name: , value: }]},
             ...
             {row: , column: , labels: [{name: , value: }, {name: , value: }]}
        ]},
        ...
        {name:
        labels: [ {name: , value: }, {name: , value: }, ... , {name: , value: }]
        wells: [
             {row: , column: , labels: [{name: , value: }, {name: , value: }]},
             ...
             {row: , column: , labels: [{name: , value: }, {name: , value: }]}
        ]},
    ]
}
```