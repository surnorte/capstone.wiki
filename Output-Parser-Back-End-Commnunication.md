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
The ImportData objects contain the data results of parsing an assay machine results file using a user specified parsing configuration. ImportData objects contain 4 fields. The first is an identifier for the experiment, which will correspond to the experiment identifier for the plate set created in the plate map editor. The second is an identifier for the parsing configuration used to get the import data. The other two fields are objects that contain the labels for the import data at the well, plate, and experiment levels. These label containing objects are really nested objects that contain all of the information to place a label correctly. 
The experimentIdentifier, plateID, row, and column values are used to match the results data with the plate maps generated in the plate editor. At the well level all labels are stored in the labels field while numeric data is stored in the rawData field as numbers rather than strings as the data came from the output file. The normalizedData field hold normalization values of the rawData. The general structure is as follows:

```
ImportData: {
       experimentID: value,     --> ID of the experimental plate map set that the results apply to, according to the db
       parsingID: value,       --> ID of the parsing configuration, according to the db
       experimentFeatures: {labels: LABEL_OBJECT}
       plates: [
          {PLATE_OBJECT}, ..., {PLATE_OBJECT} 
       ]
   }

PLATE_OBJECT
------------
{
   plateID: plateIDValue,
   labels: LABEL_OBJECT,
   rows: [{ROW_OBJECTS}, ... , {ROW_OBJECTS}]
}

ROW_OBJECT
------------
{
   columns: [{WELL_OBJECT}, ... , {WELL_OBJECT}]
}

WELL_OBJECT
-------------
{
   labels: LABEL_OBJECT,
   rawData: LABEL_OBJECT,
   normalizedData: LABEL_OBJECT,
}

LABEL_OBJECT
-----------
{category0: labelValue0, ... , categoryN: labelValueN}

```
This complex structure allow intuitive/readable calls to get values from the ImportData objects like the following:
```
importData.experimentFeatures.labels[category] 
// gives the value of the experiment level feature with the category name "category"

importData.plates[plate].rows[plateRow].columns[plateColumn].labels[category] 
// gives the value of the well level feature with plate index number "plate", row index "plateRow", and column index
// "plateColumn" 
                                             

importData.plates[plate].labels[category]  
// gives the value of the plate level feature label with the category name "category" of the plate at index number
// "plate"
importData.plates[plate].plateID // gives the plate identifier of the plate at index number "plate"
```

a sample of what an import data object looks like for a file import containing 24 16x24 well plates is as follows:

```
ImportData {
   experimentID: "00483952"
   parsingID: "30402204"
   experimentFeatures: {
      labels: {
         author: "Peter H"
         date: "19-Oct-2006"
      }
   }
   plates: [
      {
         plateID: "0038582478",
         labels: {
            temp: "23.5"
         },
         rows: [
            {
               columns: [
                  {
                     labels: {
                        Rate: "19.484",
                        MSE: "0.0110",
                        WellQC: "Good"
                     }
                     rawData: {
                        Rate: 19.484,
                        MSE: 0.0110
                     }
                     normalizedData: {
                        Rate: -0.45399
                        MSE: 1.64532
                     }
                  },
                  {<< column 1 not shown for the sake of brevity>>},
                  {<< column 2 not shown for the sake of brevity>>},
                  {<< column 3 not shown for the sake of brevity>>},
                  {<< column 4 not shown for the sake of brevity>>},
                  {<< column 5 not shown for the sake of brevity>>},
                  {<< column 6 not shown for the sake of brevity>>},
                  {<< column 7 not shown for the sake of brevity>>},
                  {<< column 8 not shown for the sake of brevity>>},
                  {<< column 9 not shown for the sake of brevity>>},
                  {<< column 10 not shown for the sake of brevity>>},
                  {<< column 11 not shown for the sake of brevity>>},
                  {<< column 12 not shown for the sake of brevity>>},
                  {<< column 13 not shown for the sake of brevity>>},
                  {<< column 14 not shown for the sake of brevity>>},
                  {<< column 15 not shown for the sake of brevity>>},
                  {<< column 16 not shown for the sake of brevity>>},
                  {<< column 17 not shown for the sake of brevity>>},
                  {<< column 18 not shown for the sake of brevity>>},
                  {<< column 19 not shown for the sake of brevity>>},
                  {<< column 20 not shown for the sake of brevity>>},
                  {<< column 21 not shown for the sake of brevity>>},
                  {<< column 22 not shown for the sake of brevity>>},
                  {<< column 23 not shown for the sake of brevity>>}
               ]
            },
            {<< row 1 not shown for the sake of brevity>>},
            {<< row 2 not shown for the sake of brevity>>},
            {<< row 3 not shown for the sake of brevity>>},
            {<< row 4 not shown for the sake of brevity>>},
            {<< row 5 not shown for the sake of brevity>>},
            {<< row 6 not shown for the sake of brevity>>},
            {<< row 7 not shown for the sake of brevity>>},
            {<< row 8 not shown for the sake of brevity>>},
            {<< row 9 not shown for the sake of brevity>>},
            {<< row 10 not shown for the sake of brevity>>},
            {<< row 11 not shown for the sake of brevity>>},
            {<< row 12 not shown for the sake of brevity>>},
            {<< row 13 not shown for the sake of brevity>>},
            {<< row 14 not shown for the sake of brevity>>},
            {<< row 15 not shown for the sake of brevity>>},
         ]  
      },
      {<< plate 1 not shown for the sake of brevity>>},
      {<< plate 2 not shown for the sake of brevity>>},
      {<< plate 3 not shown for the sake of brevity>>},
      {<< plate 4 not shown for the sake of brevity>>},
      {<< plate 5 not shown for the sake of brevity>>},
      {<< plate 6 not shown for the sake of brevity>>},
      {<< plate 7 not shown for the sake of brevity>>},
      {<< plate 8 not shown for the sake of brevity>>},
      {<< plate 9 not shown for the sake of brevity>>},
      {<< plate 10 not shown for the sake of brevity>>},
      {<< plate 11 not shown for the sake of brevity>>},
      {<< plate 12 not shown for the sake of brevity>>},
      {<< plate 13 not shown for the sake of brevity>>},
      {<< plate 14 not shown for the sake of brevity>>},
      {<< plate 15 not shown for the sake of brevity>>},
      {<< plate 16 not shown for the sake of brevity>>},
      {<< plate 17 not shown for the sake of brevity>>},
      {<< plate 18 not shown for the sake of brevity>>},
      {<< plate 19 not shown for the sake of brevity>>},
      {<< plate 20 not shown for the sake of brevity>>},
      {<< plate 21 not shown for the sake of brevity>>},
      {<< plate 22 not shown for the sake of brevity>>},
      {<< plate 23 not shown for the sake of brevity>>},
   ]
}

```


# Server Methods

## Equipment

equipment/save
-------------
expects a JSON structure according to the above definition


## Results

result/read/id          
-------------
id of the Results, returns a JSON structure according to the above definitions


rawData/save               
-------------
expects a JSON structure according to the above definitions
returns JSON with an error if something failed if not the structure
