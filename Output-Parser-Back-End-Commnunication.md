# Data Interchange Structure

The Client and the Back End will be exchanging JSON objects with the information of the Output parser configuration.

## JSON Structure

Following there is a JSON example of the output parser configuration. Data of the CSV file will come in the "experimentFeatures" field.

```
{
  "name": "abc",
  "machineName": "defg",
  "description": "test6",
  "exampleFileName": "envisionMultiPlate copy.txt",
  "exampleFileContents": [
    
  ],
  "delimiter": "tab",
  "plate": {
    "featureLabel": "plate",
    "description": "",
    "topLeftCoords": [
      1,
      1
    ],
    "bottomRightCoords": [
      21,
      26
    ],
    "topLeftValue": "Barcode Assay: ",
    "bottomRightValue": "1.184\r",
    "relativeToLeftX": 1,
    "relativeToLeftY": 1,
    "color": 0,
    "typeOfFeature": "plate"
  },
  "experimentFeatures": [
    
  ],
  "features": [
    {
      "featureLabel": "data plate",
      "description": "",
      "topLeftCoords": [
        6,
        3
      ],
      "bottomRightCoords": [
        21,
        26
      ],
      "topLeftValue": "1.2475",
      "bottomRightValue": "1.184\r",
      "relativeToLeftX": 2,
      "relativeToLeftY": 5,
      "color": 1,
      "typeOfFeature": "data",
      "importData": true
    },
    {
      "featureLabel": "temperature",
      "description": "",
      "topLeftCoords": [
        6,
        2
      ],
      "bottomRightCoords": [
        6,
        2
      ],
      "topLeftValue": "22.7",
      "bottomRightValue": "22.7",
      "relativeToLeftX": 1,
      "relativeToLeftY": 5,
      "color": 2,
      "typeOfFeature": "unique",
      "importData": true
    }
  ],
  "multiplePlatesPerFile": true,
  "multipleValuesPerWell": false,
  "gridFormat": true
}

```
## Import Data
The ImportData objects will contain the data results of parsing a assay machine results file using a user specified parsing configuration. ImportData objects contain 4 fields. The first is an identifier for the experiment, which will correspond to the experiment identifier for the plate set created in the plate map editor. The other three fields are objects that contain the labels for the import data at the well, plate, and experiment levels. These label containing objects are really nested objects that contain all of the information to place a label correctly the general structure is as follows:

```
function ImportData(experimentIdentifier){
    this.experimentIdentifier = -1;
    this.experimentLabels = {category -> label}; // a 1D - object keyed on category
    this.plateLabels = {plateId -> {category -> label}};  // a 2D nested object keyed on plateID, then category
    this.wellLabels = {plateId->{row->{column->{category->label}}}}  // a 4D nested object keyed on plateID, well 
                                                                     // row, well column, and then category
}
```

a sample of what an import data object looks like is as follows:

```
[Log] ImportData (parsingConfigCreator.js, line 123)
experimentFeatures: Object
author: "Peter H
"
date: "19-Oct-2006
"
__proto__: Object
experimentIdentifier: "test identifier"
plateFeatures: Object
wellFeatures: Object
plate 0: Object
0: Object
0: Object
MSE: "0.0110"
Rate: "19.484"
__proto__: Object
1: Object
MSE: "0.0032"
Rate: "20.471"
__proto__: Object
2: Object
3: Object
4: Object
5: Object
6: Object
7: Object
8: Object
9: Object
10: Object
11: Object
12: Object
13: Object
14: Object
15: Object
16: Object
17: Object
18: Object
19: Object
20: Object
21: Object
22: Object
23: Object
__proto__: Object
1: Object
0: Object
MSE: "0.0021"
Rate: "18.346"
__proto__: Object
1: Object
2: Object
3: Object
4: Object
5: Object
6: Object
7: Object
8: Object
9: Object
10: Object
11: Object
12: Object
13: Object
14: Object
15: Object
16: Object
17: Object
18: Object
19: Object
20: Object
21: Object
22: Object
23: Object
__proto__: Object
2: Object
3: Object
4: Object
5: Object
6: Object
7: Object
8: Object
9: Object
10: Object
11: Object
12: Object
13: Object
14: Object
15: Object
__proto__: Object
plate 1: Object
plate 2: Object
plate 3: Object
plate 4: Object
plate 5: Object
plate 6: Object
plate 7: Object
plate 8: Object
plate 9: Object
plate 10: Object
plate 11: Object
plate 12: Object
plate 13: Object
plate 14: Object
plate 15: Object
plate 16: Object
plate 17: Object
plate 18: Object
plate 19: Object
plate 20: Object
plate 21: Object
plate 22: Object
plate 23: Object
plate 24: Object
plate 25: Object
plate 26: Object
plate 27: Object
plate 28: Object
plate 29: Object
plate 30: Object
plate 31: Object
plate 32: Object
plate 33: Object
plate 34: Object
plate 35: Object
plate 36: Object
plate 37: Object
plate 38: Object
plate 39: Object
plate 40: Object
plate 41: Object
plate 42: Object
plate 43: Object
plate 44: Object
plate 45: Object
plate 46: Object
plate 47: Object
plate 48: Object
plate 49: Object
plate 50: Object
plate 51: Object
plate 52: Object
plate 53: Object
plate 54: Object
plate 55: Object
plate 56: Object
plate 57: Object
plate 58: Object
plate 59: Object
plate 60: Object
plate 61: Object
plate 62: Object
plate 63: Object
0: Object
0: Object
MSE: "0.0003"
Rate: "23.650"
__proto__: Object
1: Object
2: Object
3: Object
4: Object
5: Object
6: Object
7: Object
8: Object
9: Object
10: Object
11: Object
12: Object
13: Object
14: Object
15: Object
16: Object
17: Object
18: Object
19: Object
20: Object
21: Object
22: Object
23: Object
__proto__: Object
1: Object
2: Object
3: Object
4: Object
5: Object
6: Object
7: Object
8: Object
9: Object
10: Object
11: Object
12: Object
13: Object
14: Object
15: Object
__proto__: Object
plate 64: Object
plate 65: Object
plate 66: Object
plate 67: Object
plate 68: Object
plate 69: Object
plate 70: Object
plate 71: Object
__proto__: Object
__proto__: ImportData

```