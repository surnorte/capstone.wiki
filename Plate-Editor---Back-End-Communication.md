# Data Interchange Structure

The Client and the Back End will be exchanging JSON objects with the information of the Plate Editor.

## Template structure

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
    width:
    height:
    description:
    plates: {
        name: XXX, 
        labels: [ {LABEL_OBJECT}, {LABEL_OBJECT}, ... , {LABEL_OBJECT}],
        wells: [
             {row: , column: , control: , groupName: , labels: [{LABEL_OBJECT}, {LABEL_OBJECT}]},
             ...
             {row: , column: , control: , groupName: , labels: [{LABEL_OBJECT}, {LABEL_OBJECT}]}
        ]
     }
    
}

eg:
{
   "plate": {
       "wells": [
           {
               "row": "2",
               "column": "2",
               "control": null,
               "labels": [{LABEL_OBJECT}, {LABEL_OBJECT}],
               "groupName": "A1"
           }
       ]
   }
}
```

## Plate structure (PlateSet)

```
{
  "plate": {
      "assay": "optional description of the assay",
      "labels": [ set of labels for the plate level ],
      "experimentID": 'XXX',           --> this field is required
      "templateID": 'XXX',             --> this field is required
      "plateID": 'barcode',            --> this field is required
      "wells": [
          {
              "row": "2",
              "column": "2",
              "labels": []
          }
      ]
  }
}
```

### Structure for the labels
```
{category: , name: , value: , id: }
```
**id**: optional field that corresponds to the id of the database. For example, when completing the compounds, it would be selected from a list (if not added). So when the label is selected, the id is passed. If not, the category/name/value for creating a new label.

# Server Methods

plateTemplate/getPlate/id
-------------
id of the template, returns JSON structure according to the above definition

plateTemplate/save          
-------------
expects a JSON structure according to the above definition

plate/read/id               
-------------
id of the PlateSet, returns a JSON structure of the plateaccording to the above definition 

plate/save
-------------
expects a JSON structure according to the above definition
