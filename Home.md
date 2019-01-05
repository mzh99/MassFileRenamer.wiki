**MassFileRenamer** is a C# Class Library for performing directory traversal + mass renaming of files matching your criteria.

Periodically, you may find yourself requiring an intelligent file-renaming capability which cannot be done easily with your OS tools. Good-bye Powershell script and hello MassFileRenamer!

The "intelligence" portion is the ability to inject C# script into the "rename file" phase, providing many more capabilities. To view a fully functional Windows Desktop program utilizing these capabilities, visit the FileRenamer-Desktop repo.

The scripting engine supports string functions such as `substr()`, functions from `System.IO` such as `Path.GetFileNameWithoutExtension()`, `Path.GetExtension()`, and `Path.ChangeExtension()`, as well as extra powerful string functions from my own MHString repo.

The following variables are available to any scripting code:
* (string) **FullName**: the full path and file name.
* (string) **FileName**: just the file name, no path (most frequently used).
* (long) **FileLength**: the file size in bytes.
* (long) **FileNum**: a unique sequential number generated for each file matching the criteria.
* (DateTime) **CreationTime**: the file creation date-time stamp.
* (DateTime) **LastWriteTime**: the file last update date-time stamp.
