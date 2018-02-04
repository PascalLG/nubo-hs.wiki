# Uninstall

## macOs / Linux

To uninstall nubo on UNIX-like systems, simply delete the client application.

* Open a terminal and run `sudo rm /usr/local/bin/nubo`
* If necessary, delete any synchronised folder you manually created.

## Windows

The installer creates an entry in the *Uninstall program* section of the Control Panel. You can have the application removed by simply selecting `nubo` in this list and clicking *Uninstall*.

If this does not work, or if you wish to manually remove nubo:

* Delete the `Nubo` folder under `C:\Program Files (x86)`
* Restore the PATH environment variable:
    * Open the Control Panel and navigate to *System and Security / System*
    * Click on the *Advanced parameters* link in the left pane to open the *System parameters* dialog box
    * In the *Advanced* tab, click the *Environment Variables* button
    * In the *System variables* list, locate the `Path` variable and click *Edit*
    * Remove `C:\Program Files (x86)\Nubo`
    * Validate by clicking OK. You may have to close all Console windows for the change to take effect.
* If necessary, delete any synchronised folder you manually created.
