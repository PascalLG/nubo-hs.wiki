If you want to contribute, or if you just want to play around with the source code, here is how to compile Nubo. Note: all the scripts below are designed for ``bash`` under macOS, unless stated otherwise. They should work with other flavours of UNIX though.

# Versionning

Before building anything, you may want to change the nubo version number. This is what the ``patchversion.sh`` script is for. Just run that script from the ``./Prod`` directory, specifying the desired version number as parameter. This patches all the required files to inject that new version string into both the server and the client application, namely:

* [Server/php/version.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/version.php)
* [Client/nubo.cabal](https://github.com/PascalLG/Nubo/blob/master/Client/nubo.cabal)
* [Prod/pack-macos.sh](https://github.com/PascalLG/Nubo/blob/master/Prod/pack-macos.sh)
* [Prod/pack-linux.sh](https://github.com/PascalLG/Nubo/blob/master/Prod/pack-linux.sh)

The versioning follows the scheme: *major.minor.revision.build*. The script rejects any ill-formed version number.

# Building

## Server

In the ``./Prod`` directory, the ``pack-server.sh`` script generates an installer for the server application. This zips the content of the ``./Server``folder excluding the local test database, encodes the resulting archive in base64, and embeds that data into the necessary PHP code to produce a self-extracting ``nubo.php`` file.

This ``bash`` script requires ``zip``, ``base64`` and ``fold``. All these commands are installed by default on macOS, but you may have to install extra packages on other UNIX flavours.

## Client

The client application is a regular Haskell project based on Stack and Cabal. If necessary, you can install the required tool chain on your computer by following the instructions on the [Stack](https://docs.haskellstack.org/en/stable/README/) homepage.

Once you have a running Haskell compiler, to build nubo on macOS or Linux:

* Open a terminal
* Change directory to ``./Client``
* Run ``stack build``
* If you wish to run unit tests, run ``stack test``

Depending on your Linux distribution, Stack may abort with an error message complaining about missing SQLite3. Just install the missing libraries by running: ``sudo apt-get install sqlite3 libsqlite3-dev`` and try again.

Compilation on Windows requires a little bit more work. Besides the Stack toolchain, you must [download the source code and precompiled DLLs](http://sqlite.org/download.html) of SQLite3. Copy all these files into a folder, for example ``c:\sqlite``. Also copy the DLLs to ``c:\Windows\System32`` – this will prove useful later. Then:

* Open a terminal
* Change directory to ``.\Client``
* Run ``stack build --extra-lib-dirs=c:\sqlite --extra-include-dirs=c:\sqlite``
* If you wish to run unit tests, run ``stack test --extra-lib-dirs=c:\sqlite --extra-include-dirs=c:\sqlite``

*Support for Windows is experimental. There is no installer, some minor features like the fancy colours in the command line output are not supported yet, and due to [this bug](https://ghc.haskell.org/trac/ghc/ticket/4471), display problems are expected with filenames containing non-ASCII characters.*

Once nubo is build, you can generate packages. All the required scripts are found in ``./Prod``

* On macOS, run ``sudo ./pack-macos.sh`` to generate ``nubo.pkg``
* On Linux, run ``sudo ./pack-linux.sh`` to generate ``nubo.deb``
* (There is no installer yet for Windows)

## Cross-compilation

Unfortunately, Haskell does not support cross-compilation. The simplest way of building the client application for all platforms on a single macOS machine is to use [VMs](https://www.virtualbox.org/) to host minimal installations of Windows 10 and Ubuntu, and then to share the folder containing the source code between all these VMs.

By construction, Haskell stores build products and intermediate files in different folders for each platform. You can safely run Stack for macOS, Stack for Linux and Stack for Windows in the same folder.

## Debugging

You usually develop and debug using the Haskell REPL. To start GHCi: change directory to ``./Client`` and run ``stack repl``.

Note that the source directory includes a hidden ``.ghci`` file. It defines command line options that are passed to GHCi but not to GHC, in other words options that apply when debugging in REPL mode but not when compiling a release build. This is used in ``./Client/src/Config.hs`` to change the working directory to ``./Sandbox`` when experimenting interactively with the synchronisation algorithm.