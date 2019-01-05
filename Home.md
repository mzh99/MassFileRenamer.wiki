**MassFileRenamer** is a C# Class Library for performing directory traversal + mass renaming of files matching your criteria.

Periodically, you may find yourself requiring an intelligent file-renaming capability which cannot be done easily with your OS tools. Good-bye Powershell script and hello MassFileRenamer!

The "intelligence" portion is the ability to inject C# script into the "rename file phase," allowing you many more capabilities. To view a fully functional Windows Desktop program utilizing these capabilities, visit the FileRenamer-Desktop repo.

The scripting engine supports string functions such as `substr()`, functions from `System.IO` such as `Path.GetFileNameWithoutExtension()`, `Path.GetExtension()`, and `Path.ChangeExtension()`, as well as extra powerful string functions from my own MHString repo.
