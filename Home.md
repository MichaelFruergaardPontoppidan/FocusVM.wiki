Welcome to the FocusVM wiki!

This ConsoleApp (re)moves X++ models that are not required for an X++ engineering work load.

# Usage 
FocusVM <modelname>

This will keep the model with modelname and all its dependencies. 

Other models in C:\AOSService\LocalPackages will be moved to C:\AOSService\LocalPackagesBackup  
Other models in %INETROOT%\source\metadata will be moved to %INETROOT%\..\Backup\source\metadata

1
![](images/after.png)

2
![](wiki/images/before.png)