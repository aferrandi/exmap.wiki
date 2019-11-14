Look in the folder functions of the **server** project.  
Here are the files related to **operations** (functions with 2 parameters) and **applications** (functions with one parameter). 
 
To add a function:
* add its name to the list in [OperationTypes.hs](https://github.com/aferrandi/exmap/blob/master/server/src/functions/OperationTypes.hs).
* in the file [Operation.hs](https://github.com/aferrandi/exmap/blob/master/server/src/functions/Operations.hs) add the function definition and update the **operationRepository** function so that it returns the new function.
