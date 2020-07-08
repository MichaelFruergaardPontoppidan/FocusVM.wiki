Welcome to the FocusVM wiki!

This ConsoleApp (re)moves X++ models that are not required for an X++ engineering work load.

# Usage 
FocusVM <modelname>

This will keep the model with <modelname> and all its dependencies. 

Other models in C:\AOSService\LocalPackages will be moved to C:\AOSService\LocalPackagesBackup  
Other models in %INETROOT%\source\metadata will be moved to %INETROOT%\..\Backup\source\metadata

Here is an example of before (250 models) and after (100 models)

## Before
![](images/Before.png)

## After
![](images/After.png)