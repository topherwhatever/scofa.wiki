Welcome to the scofa wiki!
# Broadly
**Concept**
### Scripts are broken into functions with minimal user manipulation

**package functions should:**
* return an object (named list), often a modified version of input list
* write to a file
* [optional] execute external process (e.g., run winsteps)



## Takeaways

The package project has highlighted some faults and reinforced some ambitions of for a project such as this.

1.  Overarching philosophy
    1.  Outlining the design philosophy

    2.  Use the philosophy to guide the creation of the functions

        1.  e.g., If the philosophy is flexibility, smaller functions with more user input via arguments is the result.
2.  Carrying objects from step to step, function to function, in a standardized way allows for potential expansion in the future. For example, info_list is an R list object that can be saved as RDS which could be converted to python dictionary
