Each instance file consists of groups, which each consist of bins and wafers.

For a detailed desciption about the problem instances please refer to ...

The instances are available in .csv format. Each line consists of 9 comma separated values. 

A group is indicated by (for example): 

`Group1,CWAP,,,,,,,,`

Then, two tables follow, the first one contains the bins and the second contains the wafers.

The table that contains the bins starts with:

`BINS,,,,,,,,,`

Followed by the following column headers:

`WaferType,QtyNeeded,FeasibleClasses,,,,,,`

Followed by multiple lines with values that look like (for example):

`331202387691,238589,20,23,,,,,`

After the bin table, the table that contains the wafers starts with:

`WAFERS,,,,,,,,,`

Similarly, followed by some column headers:

`WaferType,ID,QtyTotal,Qty20,Qty21,Qty22,Qty23,Qty24,Qty25`

Followed by multiple lines with values that look like (for example):

`331202387691,W95Y3W05,170028,0,0,0,170028,0,0`
