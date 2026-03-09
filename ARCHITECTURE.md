

https://github.com/coreutils/coreutils <-- Clone and branch (cut-- (if minus signs are allowed in branch names, otherwise "minus")) Modify the cut utility as follows:

Modfidy cut: 

Modify helptext:
  -f, --fields=LIST
         select only these fields;  also print any line that contains
         no delimiter character, unless the -s option is specified, allows negative values

For negative list value(s), get value from the END, so -1 is the last one, -2 is the second to last. Allow a LIST of mixed positive and negative values. 

Consider scanning from the end for negative fields.

In define authors 	cut.c ln 45, add Michael Collard to proper name list. 

Rebuild only cut if possible, and create test it with pwd | cut -d '/' -f -1 and verify ti's the cwd

Code changes pass only if test passes. 

Ensure branch can be rebased in case there's upgrades to the underlying code.
