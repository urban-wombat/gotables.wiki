# What Is A gotable?

A gotable is a table of data with the following sections:
1. A table name in square brackets.
2. A row of 1 or more column names and data types.
3. Rows of data.

Here's an example:

    [my_table]
    Flintstone Age Married Height
    string     int bool    float32
    "Fred"     33  true    1.8
    "Wilma"    31  true    1.6
    "Pebbles"   4  false   0.8

Many of the Go data types can be used. (Not yet implemented: complex64, complex128, rune, byte.)

