Look in the folder functions of the **server** project.  
Here are the files related to **operations** (functions with 2 parameters) and **applications** (functions with one parameter). 
 
If the new function is an operation:
* add its name to the list in [OperationTypes.hs](https://github.com/aferrandi/exmap/blob/master/server/src/functions/OperationTypes.hs).
* in the file [Operation.hs](https://github.com/aferrandi/exmap/blob/master/server/src/functions/Operations.hs) add the function definition and update the **operationRepository** function so that it returns the new function.

If the new function is an application:
* add its name to the list in [ApplicationTypes.hs](https://github.com/aferrandi/exmap/blob/master/server/src/functions/ApplicationTypes.hs).
* in the file [Application.hs](https://github.com/aferrandi/exmap/blob/master/server/src/functions/Applications.hs) add the function definition and update the **applicationRepository** function so that it returns the new function.