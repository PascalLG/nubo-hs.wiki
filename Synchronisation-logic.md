# Synchronisation logic

Synchronising the content of two folders is at the heart of the client application. The implementation is found in [Logic.hs](https://github.com/PascalLG/Nubo/blob/master/Client/src/CmdSync/Logic.hs) and it is very straightforward: it is less than 200 lines of code.

To achieve synchronisation, the algorithm takes four elements into account:

* The local file list, i.e. the actual content of the nubo drive. It is built by recursively browsing directories from the root of the drive (See [FileHelper.hs](https://github.com/PascalLG/Nubo/blob/master/Client/src/FileHelper.hs)).
* The remote file list, i.e. the actual content of the nubo server. The client retrieves it by sending the API a `directory` command.
* The cache file list, i.e. the content of the nubo drive at the end of the previous synchronisation. It is stored in the client database.
* The direction or priority, i.e. whether the user wants to favour local or remote version of files, should conflicts arise.

These three lists have the same format. For each file, they contain its name and the hash (SHA-256) of its content. By convention, in case the name refers to a directory, the hash is an empty string. Technically, these lists are represented by the `[(UFilePath, ByteString)]` type. They are sorted on the file name.

## Canonicalised file names

Operating systems use different conventions to store path and file names. For example, Windows uses a backslash as path separator while other systems use a slash. Nowadays all systems are Unicode based, but Linux uses precomposed characters to represent accented letters while macOS always decomposes them. So, nubo has to *canonicalise* all file names before it can safely compares them.

In the implementation, a canonicalised name is represented by the `UFilePath` type (which is simply an alias to `Data.Text`). By convention, these universal paths:

* Use slashes as path separators.
* Do not contain useless path components: `Path/To/File` is ok but `./Path/To/File`, `/Path/To/File` or `Path/./To/File` are not.
* Are [NFC-normalised](http://unicode.org/reports/tr15/): all successive characters that can be replaced by a precomposed character are actually replaced.

Note: when building the local list of files, nubo also populates a map to associate local and canonicalised names. This map proves useful later, during the actual synchronisation, to get back local files from their canonicalised names.

## Determining changes

The first step of the algorithm consists in determining what changed since the last synchronisation, both locally and remotely. To determine which files changed on the local computer, we compare the local list to the cache. To determine which files changed on other computers, we compare the remote list to the cache.

When comparing these lists, only four cases may appear:

* A file is in the actual list but not in the cache: it means it has been created after the last synchronisation.
* A file is in the cache but not in the actual list: it has been deleted.
* A file is in both lists but the hashes are different: it has been modified.
* A file is in both lists and the hashes are equal: it has not been modified.

The lists being all sorted on the same key, the operation can be done in one pass in parallel on both lists. The implementation can be found in the `computeChanges` function.

## Determining actions

The second step of the algorithm consists in determining which actions should be undertaken so that the local and the remote file lists become identical. To achieve this, we take the list of remote changes and the list of local changes we have just computed at the previous step, and we compare them file by file.

There are a lot of possible cases. Here are a few examples:

* A file has been modified locally but not remotely: it must be uploaded to the server.
* A file has been modified remotely but not locally: it must be downloaded from the server.
* A file has been deleted both locally and remotely: there is nothing to do except updating the cache.
* A file has been modified both locally and remotely: unless the user specified a synchronisation priority, they must be reported a conflict.

Refer to the implementation of `computeActions` for a comprehensive list of possible cases. As for the previous step, the operation is carried out in one pass, thanks to the sorting order.

You can also check the related unit tests in [CmdSyncSpec.hs](https://github.com/PascalLG/Nubo/blob/master/Client/test/CmdSyncSpec.hs).

## Playing the actions

The last step of the algorithm consists in actually playing the actions determined by the previous operation. Most actions are very simple: download or upload a file, create or delete a directory, update the cache, and so on. We must pay attention to details, though.

All actions must be implemented in such a way that if nubo crashes at whatever moment, it can recover later. For example, when downloading a file, the content is first written to a temporary file, then the actual file is replaced atomically by this temporary file, then the cache is updated. If any of these operations fails, no data is lost: at worst, nothing happens, or a temporary file is orphaned, or the user file is ok but the cache is not updated. The next synchronisation will fix these inconsistencies without any consequences.

For the same reason, the cache is updated file by file, after each successful action, instead of being updated in one big transaction at the end of the synchronisation. This avoids leaving the database in an inconsistent state in case the synchronisation never terminates, either because of a crash, a network failure, or simply a kill or an interrupt (Ctrl+C) signal.

Actions must also be played in the right order. For example, we cannot create a file before having created the folder it resides in. Conversely, we cannot delete a folder until we have deleted its content. The currently implemented order is as follows:

* First we create all directories that must be created, in alphabetical order so that shorter paths are created before deeper paths.
* Then we process all files (creation, modification and deletion).
* Then we remove all directories that must be removed, in reverse alphabetical order so that deeper paths are deleted before shorter paths.

This could be improved in a future version.

All actions are implemented in [Actions.hs](https://github.com/PascalLG/Nubo/blob/master/Client/src/CmdSync/Actions.hs). The overall synchronisation mechanism is driven from [CmdSync.hs](https://github.com/PascalLG/Nubo/blob/master/Client/src/CmdSync.hs).

By construction, at the end of a synchronisation, if there were no unresolved conflicts, the cache, the local and the server lists are all identical. The system is then ready for the next synchronisation.
