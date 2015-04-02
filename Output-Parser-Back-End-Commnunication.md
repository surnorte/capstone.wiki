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
The ImportData objects will contain the data results of parsing an assay machine results file using a user specified parsing configuration. ImportData objects contain 5 fields. The first is an identifier for the experiment, which will correspond to the experiment identifier for the plate set created in the plate map editor. The second is an identifier for the template. The other three fields are objects that contain the labels for the import data at the well, plate, and experiment levels. These label containing objects are really nested objects that contain all of the information to place a label correctly. 
The experimentIdentifier, plateID, row, and column values are used to match the results data with the plate maps generated in the plate editor. The general structure is as follows:

```
ImportData: {
       experimentId: value,     --> ID of the experimental plate map set that the results apply to, according to the db
       parsingId: value,       --> ID of the parsing configuration, according to the db
       experimentFeatures: {
            labels: [{key: XXX, value: XXX}, ... , {key: XXX, value: XXX}]
       },
       plates: [
          {PLATE_OBJECT}, ..., {PLATE_OBJECT} 
       ]
   }

PLATE_OBJECT
------------
{
   labels: [{key: XXX, value: XXX}, ... , {key: XXX, value: XXX}],
   rows: [{ROW_OBJECTS}, ... , {ROW_OBJECTS}]
}

ROW_OBJECTS
------------
{
   columns: [{WELL_OBJECT}, ... , {WELL_OBJECT}]
}

WELL_OBJECT
-----------
{
   labels: [{key: XXX, value: XXX}, ... , {key: XXX, value: XXX}]
}
```

a sample of what an import data object looks like for a file import containing 24 16x24 well plates is as follows:

```
ImportData {
   experimentIdentifier: "004852856"
   experimentFeatures: {
      author: "Peter H"
      date: "19-Oct-2006"
   }
   plateFeatures: {
      plate 0: {
         deviation: "1.3"
         temp: "22.7"
      }
      plate 1: {
         deviation: "1.7"
         temp: "23.5"
      }
      plate 2: << contents not shown for brevity>>
      plate 3: << contents not shown for brevity>>
      plate 4: << contents not shown for brevity>>
      plate 5: << contents not shown for brevity>>
      plate 6: << contents not shown for brevity>>
      plate 7: << contents not shown for brevity>>
      plate 8: << contents not shown for brevity>>
      plate 9: << contents not shown for brevity>>
      plate 10: << contents not shown for brevity>>
      plate 11: << contents not shown for brevity>>
      plate 12: << contents not shown for brevity>>
      plate 13: << contents not shown for brevity>>
      plate 14: << contents not shown for brevity>>
      plate 15: << contents not shown for brevity>>
      plate 16: << contents not shown for brevity>>
      plate 17: << contents not shown for brevity>>
      plate 18: << contents not shown for brevity>>
      plate 19: << contents not shown for brevity>>
      plate 20: << contents not shown for brevity>>
      plate 21: << contents not shown for brevity>>
      plate 22: << contents not shown for brevity>>
      plate 23: << contents not shown for brevity>>
   }

experiment.experimentId
experiment.plates[0].labels[]
experiment.plates[PLATE NR].rows[ROW NR].columns[COLUMN NR].labels[]
ImportData.plates[0].rows[0].columns[0].lables[0].key 

   ImportData: {
       experimentId: value,     --> ID of the Experiment, according to the db
       templateId: value,       --> ID of the Template, according to the db
       experimentFeatures: {
            labels: [{key: XXX, value: XXX}, ... , {key: XXX, value: XXX}]
       },
       plates: [
          {PLATE_OBJECT}, ..., {PLATE_OBJECT} 
       ]
   }

PLATE_OBJECT
------------
{
   labels: [{key: XXX, value: XXX}, ... , {key: XXX, value: XXX}],
   rows: [{ROW_OBJECTS}, ... , {ROW_OBJECTS}]
}

ROW_OBJECTS
------------
{
   columns: [{WELL_OBJECT}, ... , {WELL_OBJECT}]
}

WELL_OBJECT
-----------
{
   labels: [{key: XXX, value: XXX}, ... , {key: XXX, value: XXX}]
}
plates[0]       
0: {
         0: {
            0: {
               MSE: "0.0110"
               Rate: "19.484"
            }
            1: {
               MSE: "0.0032"
               Rate: "20.471"
            }
            2: << contents not shown for brevity>>
            3: << contents not shown for brevity>>
            4: << contents not shown for brevity>>
            5: << contents not shown for brevity>>
            6: << contents not shown for brevity>>
            7: << contents not shown for brevity>>
            8: << contents not shown for brevity>>
            9: << contents not shown for brevity>>
            10: << contents not shown for brevity>>
            11: << contents not shown for brevity>>
            12: << contents not shown for brevity>>
            13: << contents not shown for brevity>>
            14: << contents not shown for brevity>>
            15: << contents not shown for brevity>>
            16: << contents not shown for brevity>>
            17: << contents not shown for brevity>>
            18: << contents not shown for brevity>>
            19: << contents not shown for brevity>>
            20: << contents not shown for brevity>>
            21: << contents not shown for brevity>>
            22: << contents not shown for brevity>>
            23: << contents not shown for brevity>>
         }
         1: {
            0: {
               MSE: "0.0021"
               Rate: "18.346"
            }
            1: << contents not shown for brevity>>
            2: << contents not shown for brevity>>
            3: << contents not shown for brevity>>
            4: << contents not shown for brevity>>
            5: << contents not shown for brevity>>
            6: << contents not shown for brevity>>
            7: << contents not shown for brevity>>
            8: << contents not shown for brevity>>
            9: << contents not shown for brevity>>
            10: << contents not shown for brevity>>
            11: << contents not shown for brevity>>
            12: << contents not shown for brevity>>
            13: << contents not shown for brevity>>
            14: << contents not shown for brevity>>
            15: << contents not shown for brevity>>
            16: << contents not shown for brevity>>
            17: << contents not shown for brevity>>
            18: << contents not shown for brevity>>
            19: << contents not shown for brevity>>
            20: << contents not shown for brevity>>
            21: << contents not shown for brevity>>
            22: << contents not shown for brevity>>
            23: << contents not shown for brevity>>
         }
         2: << contents not shown for brevity>>
         3: << contents not shown for brevity>>
         4: << contents not shown for brevity>>
         5: << contents not shown for brevity>>
         6: << contents not shown for brevity>>
         7: << contents not shown for brevity>>
         8: << contents not shown for brevity>>
         9: << contents not shown for brevity>>
         10: << contents not shown for brevity>>
         11: << contents not shown for brevity>>
         12: << contents not shown for brevity>>
         13: << contents not shown for brevity>>
         14: << contents not shown for brevity>>
         15: << contents not shown for brevity>>
      }
      plate 1: << contents not shown for brevity>>
      plate 2: << contents not shown for brevity>>
      plate 3: << contents not shown for brevity>>
      plate 4: << contents not shown for brevity>>
      plate 5: << contents not shown for brevity>>
      plate 6: << contents not shown for brevity>>
      plate 7: << contents not shown for brevity>>
      plate 8: << contents not shown for brevity>>
      plate 9: << contents not shown for brevity>>
      plate 10: << contents not shown for brevity>>
      plate 11: << contents not shown for brevity>>
      plate 12: << contents not shown for brevity>>
      plate 13: << contents not shown for brevity>>
      plate 14: << contents not shown for brevity>>
      plate 15: << contents not shown for brevity>>
      plate 16: << contents not shown for brevity>>
      plate 17: << contents not shown for brevity>>
      plate 18: << contents not shown for brevity>>
      plate 19: << contents not shown for brevity>>
      plate 20: << contents not shown for brevity>>
      plate 21: << contents not shown for brevity>>
      plate 22: << contents not shown for brevity>>
      plate 23: << contents not shown for brevity>>
   }


   wellFeatures: {
      plate 0: {
         0: {
            0: {
               MSE: "0.0110"
               Rate: "19.484"
            }
            1: {
               MSE: "0.0032"
               Rate: "20.471"
            }
            2: << contents not shown for brevity>>
            3: << contents not shown for brevity>>
            4: << contents not shown for brevity>>
            5: << contents not shown for brevity>>
            6: << contents not shown for brevity>>
            7: << contents not shown for brevity>>
            8: << contents not shown for brevity>>
            9: << contents not shown for brevity>>
            10: << contents not shown for brevity>>
            11: << contents not shown for brevity>>
            12: << contents not shown for brevity>>
            13: << contents not shown for brevity>>
            14: << contents not shown for brevity>>
            15: << contents not shown for brevity>>
            16: << contents not shown for brevity>>
            17: << contents not shown for brevity>>
            18: << contents not shown for brevity>>
            19: << contents not shown for brevity>>
            20: << contents not shown for brevity>>
            21: << contents not shown for brevity>>
            22: << contents not shown for brevity>>
            23: << contents not shown for brevity>>
         }
         1: {
            0: {
               MSE: "0.0021"
               Rate: "18.346"
            }
            1: << contents not shown for brevity>>
            2: << contents not shown for brevity>>
            3: << contents not shown for brevity>>
            4: << contents not shown for brevity>>
            5: << contents not shown for brevity>>
            6: << contents not shown for brevity>>
            7: << contents not shown for brevity>>
            8: << contents not shown for brevity>>
            9: << contents not shown for brevity>>
            10: << contents not shown for brevity>>
            11: << contents not shown for brevity>>
            12: << contents not shown for brevity>>
            13: << contents not shown for brevity>>
            14: << contents not shown for brevity>>
            15: << contents not shown for brevity>>
            16: << contents not shown for brevity>>
            17: << contents not shown for brevity>>
            18: << contents not shown for brevity>>
            19: << contents not shown for brevity>>
            20: << contents not shown for brevity>>
            21: << contents not shown for brevity>>
            22: << contents not shown for brevity>>
            23: << contents not shown for brevity>>
         }
         2: << contents not shown for brevity>>
         3: << contents not shown for brevity>>
         4: << contents not shown for brevity>>
         5: << contents not shown for brevity>>
         6: << contents not shown for brevity>>
         7: << contents not shown for brevity>>
         8: << contents not shown for brevity>>
         9: << contents not shown for brevity>>
         10: << contents not shown for brevity>>
         11: << contents not shown for brevity>>
         12: << contents not shown for brevity>>
         13: << contents not shown for brevity>>
         14: << contents not shown for brevity>>
         15: << contents not shown for brevity>>
      }
      plate 1: << contents not shown for brevity>>
      plate 2: << contents not shown for brevity>>
      plate 3: << contents not shown for brevity>>
      plate 4: << contents not shown for brevity>>
      plate 5: << contents not shown for brevity>>
      plate 6: << contents not shown for brevity>>
      plate 7: << contents not shown for brevity>>
      plate 8: << contents not shown for brevity>>
      plate 9: << contents not shown for brevity>>
      plate 10: << contents not shown for brevity>>
      plate 11: << contents not shown for brevity>>
      plate 12: << contents not shown for brevity>>
      plate 13: << contents not shown for brevity>>
      plate 14: << contents not shown for brevity>>
      plate 15: << contents not shown for brevity>>
      plate 16: << contents not shown for brevity>>
      plate 17: << contents not shown for brevity>>
      plate 18: << contents not shown for brevity>>
      plate 19: << contents not shown for brevity>>
      plate 20: << contents not shown for brevity>>
      plate 21: << contents not shown for brevity>>
      plate 22: << contents not shown for brevity>>
      plate 23: << contents not shown for brevity>>
   }
}

```