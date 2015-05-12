Two different compound list formats are supported.

## Single Column
Each row should contain a single compound.  Each compound will be matched in order with the well groups from the template.

```
compoundX
compoundY
compoundZ
```

## Two Columns
Formatted as a CSV or TSV, each row should contain a well grouping name in the first column, and the compound in the second column.  If a row in the file contains a well grouping name that matches one on the plate, then that well value will be assigned the corresponding compound.  For instance, given the following compound list

```
A1,compoundX
A2,compoundY
A3,compoundZ
```

Any wells in the A1 well grouping would be assigned a label of {compound: compoundX}.