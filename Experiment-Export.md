# Plate with Doses and Compounds
Models the user's plate set of an experiment. The plate mapping process allows the user to create a logical mapping of wells on a plate with symbolic names for their contents. 


Column | Data Type | Required | Description
-------|-----------|----------|--------------
row    | int       | yes      | row field for the well coordinate
col    | int       | yes      | col field for the well coordinate
well-type | COMP, POS, NEG, EMPTY | yes | indicates the type of the substance in the well
label-name | string | no | user supplied label name
label-value | string | no | user supplied label value
compound | string | yes | name of the compound in the well
quantity    | int  | yes      | works with units to specify the amount of the substance
units    | MILLIMOLAR, MICROMOLAR, NANOMOLAR, PICOMOLAR | yes | works with quantity to specify the amount of the substance
 
- the only standard label name is 'compound'
- rows are additive 
- coordinate and well type are required and well type cannot change
- labels and compounds are optional and additive to a map of labels/compounds each keyed by their names


## Example
        #row, col, well-type, label-name, label-value, Compound, quantity, [units, defaults to MICRO]
        #
        # This is a sparse CSV. We don't need to define entries for every single cell.
        #
        0, 0, NEG, temp, 20, H20, 5.0, MICROMOLAR
        0, 0, NEG, temp, 20, NaCl, 1.0, MICROMOLAR
        0, 1, COMP, A1, 123, Cx, 1.0, MICROMOLAR
        0, 2, COMP, A1, 123, Cx, 1.0, MICROMOLAR
        0, 3, COMP, A1, 123, Cx, 1.0, MICROMOLAR
        0, 49, EMPTY,,,,
        2, 0, COMP, B, 123, Cx, 1.0, MICROMOLAR
        2, 1, COMP, B, 123, Cx, 1.0, MICROMOLAR
        2, 2, COMP, B, 123, Cx, 1.0, MICROMOLAR
        2, 3, COMP, B, 123, Cx, 1.0, MICROMOLAR
        2, 49, EMPTY,,,,
        50,50,EMPTY,,,,

## Example with repeated values
Multiple Compounds or multiple Labels within a well mapping are specified by repeating the entry for the 0,0 well with different compounds. 


