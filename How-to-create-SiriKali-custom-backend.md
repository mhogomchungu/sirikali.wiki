
An extension template looks like below.

To create a custom backend for SiriKali, take this template and then fill up all the options you need and place the file in ```~/.config/SiriKali/backends``` or in ```$INSTALL_PREFIX/share/SiriKali/backends```. 

In Microsoft Windows operating system, the extension file can be placed in ```$SIRIKALI_BINARY_FOLDER/backends``` and extension programs can be stored in ```$SIRIKALI_BINARY_FOLDER/bin```

The extension file name must have ```.json``` extension.

```
{
        "autoMountsOnVolumeCreation": false,
        "configFileArgument": "--config",
        "configFileNames": [],
        "createControlStructure": "%{createOptions} %{cipherFolder} %{mountPoint}",
        "executableName": "",
        "failedToMountTextList": [],
        "fileExtensions": [],
        "fuseNames": [],
        "idleString": "",
        "mountControlStructure": "%{mountOptions} %{cipherFolder} %{mountPoint} %{fuseOpts}",
        "names": [],
        "passwordFormat": "%{password}",
        "requiresAPassword": false,
        "reverseString": "",
        "successfullyMountedList": [],
        "supportsMountPointPaths": false,
        "unMountCommand": "",
        "version": 1.0,
        "volumePropertiesCommands": [],
        "windowsInstallPathRegistryKey": "",
        "windowsInstallPathRegistryValue": "",
        "windowsUnMountCommand": "",
        "wrongPasswordErrorCode": "",
        "wrongPasswordText": ""
}
```

Explanation for each option is below:

- names
  This option is required to contain at least one entry in the array. The first entry should be the primary name of
  the backend and ideally, should be the same as the name of the backend configuration file.

- fuseNames
  This option is required to contain at least one entry in the array. The array should contain a backend file system
  as it shows up in the file system entry in "/proc/self/mountinfo".

- fileExtensions
  If the extension deals with files, then this option should be used to specify file extensions the backend can
  handle.