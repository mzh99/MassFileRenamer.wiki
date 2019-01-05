**MassFileRenamer** is a C# Class Library for performing directory traversal + mass renaming of files matching your criteria.

Periodically, you may find yourself requiring an intelligent file-renaming capability which cannot be done easily with your OS tools. Good-bye Powershell script and hello MassFileRenamer!

The "intelligence" portion is the ability to inject C# script into the "rename file" phase, providing many more capabilities. To view a fully functional Windows Desktop program utilizing these capabilities, visit the FileRenamer-Desktop repo.

The scripting engine supports string functions such as `substr()`, functions from `System.IO` such as `Path.GetFileNameWithoutExtension()`, `Path.GetExtension()`, and `Path.ChangeExtension()`, as well as some powerful string functions from my own MHString repo.

The following variables are available to any scripting code:
* (string) **FullName**: the full path and file name.
* (string) **FileName**: just the file name, no path (most frequently used).
* (long) **FileLength**: the file size in bytes.
* (long) **FileNum**: a unique sequential number generated for each file matching the criteria.
* (DateTime) **CreationTime**: the file creation date-time stamp.
* (DateTime) **LastWriteTime**: the file last update date-time stamp.

The main workhorse in MassFileRenamer is the `ProcessFiles()` function which returns an instance of `RenameResults`. RenameResults always contains:
* `FileCount` - the count of files matched.
* `FolderCount` - the number of folders traversed.
* `ErrorCount` - the number of errors received (up to a max set by the caller).
* `ErrorMessages` - the error message(s) when ErrorCount is greater than zero.

When using the second mode of operation (see next section), RenameResults will also contain a collection of name-change data in the property named `NameChanges`. Otherwise, a disk-based output is assumed.

**Two modes of operation:**
1. Output to disk using IRenameFormatter (see next section)
2. Output to an in-memory collection. (IRenameFormatter is null)

**IRenameFormatter Interface:**
The MassFileRenamer library supports passing an implementation of `IRenameFormatter `to the constructor. This is a simple interface for handling the file rename data (old & new name). Typical uses include producing: DOS batch-files; shell scripts; and Powershell scripts. For this reason, all three of the aforementioned implementations are included. If null is passed as the `IRenameFormatter`, no disk file output will occur and `RenameResults.NameChanges` will contain the collection of file rename data.

If you'd like to produce your own implementation, the interface is:

    public interface IRenameFormatter {
        string FormatHeader();     // for any file header, if needed
        string FormatRename(OldAndNewNames rename);     // for detail lines
        string FormatTrailer();    // for file trailer, if needed
    }
