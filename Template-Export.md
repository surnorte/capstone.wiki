# CSV Format
The following rules are supported by the CSV formatters
* lines beginning with a # are comments and not part of the data
* all rows must have the same number of columns
* null values are represented by all whitespace chars for the cell
* a value read from a cell is trimmed before becoming data

## Example
    # This is a comment
    #
    # The next two rows have the same data since whitespace is trimmed
    0,  0,  1,  2, 3 , Compound-1 ,  2015-01-02T10:30:20Z
    0,0,1,2,3,Compound-1,2015-01-02T10:30:20Z
    #
    # The next row doesn't have a compound, just empty space for that col
    0,  0,  1,  2, 3 ,  ,  2015-01-02T10:30:20Z

# Template 
Models the user's layout of a plate. This format is the intended output of the Plate Template Map Wizard. The plate mapping process allows the user to create a logical mapping of wells on a plate with symbolic names for their contents. 

There will be a special label value named "compound" that tells us which compound to use. 

Column | Data Type | Required | Description
-------|-----------|----------|--------------
row    | int       | yes      | row field for the well coordinate
col    | int       | yes      | col field for the well coordinate
well-type | COMP, POS, NEG, EMPTY | yes | indicates the type of the substance in the well
label-name | string | no | user supplied label name
label-value | string | no | user supplied label value


## Example
        #row, col, well-type, (label-name, label-value)+
        #
        # This is a sparse CSV. We don't need to define entries for every single cell.
        #
        0, 0, NEG, compound, A1
        0, 0, NEG, compound, B1
        0, 1, COMP, compound, C1
        0, 2, COMP, compound, C1
        0, 3, COMP, compound, E1
        0, 49, EMPTY, , 
        2, 0, COMP, compound, G1
        2, 1, COMP, compound, G1
        2, 2, COMP, compound, H1
        2, 3, COMP, compound, H1
        2, 49, EMPTY,,
        50,50,EMPTY,,

