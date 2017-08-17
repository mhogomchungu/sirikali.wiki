## 1.0 How do i change the default mount point prefix?

By default,SiriKali uses a mount point prefix of "~/.SiriKali.tmp/".

You can change it to something else by clicking "Menu->Set Mount Point Prefix" option
and then set a folder you want to be used as a default mount point prefix.


## 2.0 How do i set custom mount point path for my volume?


Unique custom mount point path can be used through adding a volume to the favorites list and then
setting custom mount point path in the "mount point path" field.The volume should then be accessed
through the favorites list.

Favorites list is access through Menu->Favorites.


## 3.0 How do i start the application minimized?


Start the application with "-e" option. Run "sirikali --help" command from the terminal to get a list of all
supported options.

## 4.0 What does different key options means in the dialog for creating/unlocking volume?

1. "Key" entry means the password you enter will be used to create/unlock the volume.

2. "KeyFile" entry means the contents of a specified file will be used as a password to create/unlock the volume.
   This option is not very safe as the file contents will most likely be truncated on the first encountered
   new line character making effective password not as strong as expected. It is advised to use one of the
   next two options if a key file is to be used.

3. "HMAC+KeyFile" entry means the effective password will be a combination of key file contents and an empty password.
   The effective password will be produced with the following formula: 
   password = hmac_sha256( key file contents,empty password ).

4. "Key+KeyFile" entry means the effective password will be a combination of key file contents and a password.
   The effective password will be produced with the following formula: 
   password = hmac_sha256( key file contents,password ).

5. "Internal Wallet" entry means the effective password will be retrieved from LXQt internal secure storage system.
    Section 8.0 has information on how to add passwords to this backend.

6. "KDE Wallet" entry means the effective password will be retrieved from LXQt secure storage system through KDE's
   KWallet backend. Section 8.0 has information on how to add passwords to this backend.

7. "GNOME Wallet" entry means the effective password will be retrieved from LXQt secure storage system through
   libsecret backend. Section 8.0 has information on how to add passwords to this backend.

8. "OSX keychain" entry means the effective password will be retrieved from LXQt secure storage system through
   OSX keychain backend. Section 8.0 has information on how to add passwords to this backend.

## 5.0 what directories does SiriKali check for its backend executables?

Backend executables are searched in the following directories with the first entry searched first and the last 
entry searched last: "/usr/local/bin/","/usr/local/sbin/","/usr/bin/","/usr/sbin/","/bin/","/sbin/",
"/opt/local/bin","/opt/local/sbin","/opt/bin","/opt/sbin","~/bin","~/.bin".

## 6.0 How do i unlock a volume through a favorite entry without invoking a wallet?

Disable the feature by setting an option through "menu->automount favorites->automount key source->none"

## 7.0 How do i unlock a volume through a favorite entry using a key in a wallet and without showing mount dialog prompt?

1. Set your preferred password storage system through "menu->automount favorites->automount key source".

2. Unset "menu->automount favorites->show mount dialog when auto mounting".

## 8.0 How do i add a key to a secured storage system?

1. Click "menu->key storage" then select your preferred key storage system.
2. On the dialog window that shows up,click "Add".
3. On the dialog window that shows up,add your password in the appropriate fields. "Volume ID" is the full path
   to the encrypted volume folder. Click the button to the right of the field to invoke file dialog window where
   you will get the opportunity to browse to where the folder is to select it.

Last Update: Thu Aug 17 23:58:18 EAT 2017