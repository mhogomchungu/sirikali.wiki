## 1.0 How do i change the default mount point prefix?

By default,SiriKali uses a mount point prefix of "~/.SiriKali.tmp/".

You can change it to something else by clicking "Menu->Settings->Editable Options->Set Mount Point Prefix" option
and then set a folder you want to be used as a default mount point prefix.


## 2.0 How do i set custom mount point path for my volume?


Unique custom mount point path can be used through adding a volume to the favorites list and then
setting custom mount point path in the "mount point path" field.The volume should then be accessed
through the favorites list.

Favorites list is access through Menu->Favorites.


## 3.0 How do i start the application minimized?

Set the option at "Menu->Settings->General Options->Start Minimized".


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

Disable the feature by setting an option through "Menu->Settings->Manage Keys In Wallets->none"


## 7.0 How do i unlock a volume through a favorite entry using a key in a wallet and without showing mount dialog prompt?

1. Set your preferred password storage system through "Menu->Settings->Manage Keys In Wallets".

2. Unset "Menu->Settings->General Options->Show Mount Dialog When Auto Mounting".

## 8.0 How do i add a key to a secured storage system?

1. Click "Menu Settings->Manage Keys In Wallets->Key Storage" then select your preferred key storage system.
2. On the dialog window that shows up,click "Add".
3. On the dialog window that shows up,add your password in the appropriate fields. "Volume ID" is the full path
   to the encrypted volume folder. Click the button to the right of the field to invoke file dialog window where
   you will get the opportunity to browse to where the folder is to select it.

## 9.0 How do i add options to connect to an ssh server?
SiriKali on both Windows and Linux support connecting to ssh servers using sshfs using:

1. Password authentication.
2. Key agents and is tested with KeePass 2 on Windows. On windows, first configure the key agent to create a cygwin socket file and then set the path to the socket file in step 7 below.
3. Public key authentication if the private key is not password protected(See step 8 below).
4. A password protected private key when doing public key authentication should first be loaded to a key agent and then configure SiriKali to work with a key agent to connect to the ssh server.

Below are steps to configure SiriKali to connect to ssh server:

5. Click ```Creave Volume``` menu and then select ```Sshfs``` to open up ```Favorites``` dialog window with special settings for adding an sshfs volume.
6. At the ```Remote Ssh Server Address``` field, type the address to the remote server. Example: ```woof@example.com:/remote/path```
7. ```SSH_AUTH_SOCK``` environmental variables should be added to the ```SSH_AUTH_SOCK Socket Path``` field if its necessary.
8. At the ```IdentityFile Path``` field, add a full path to an ssh identity file(private key) for RSA or
     DSA authentication if the server requires it.
9. Mount options should be added in the ```Mount Options``` field and example options are ```idmap=user,StrictHostKeyChecking=no```. 
10. After doing the above, click ```Add``` to save the entry on the favorites list and then click ```Done``` to close the favorites dialog window.
11. The newly added entry can be accessed by clicking ```Favorites``` button on the main menu and then click the entry from the drop down menu.

## 10.0 How do i see logs of all commands sent to backends?
1. Press "Ctrl+D" key combo when SiriKali main GUI window has focus to show a debug window. 
2. Use SiriKali normally and observe logs showing up on the debug window.

## 11.0 How to tell SiriKali what backend to use if a custom config file has a name SiriKali does not recognize?

Prefix the path you give to SiriKali with ```[[[XYZ]]]``` where ```XYZ``` is the name of the backend. For example, if you want a CryFS volume to have a custom config file that is named "woof.bar" and it is located at "/abc/def", then give SiriKali the path to the config that looks like:
 ```[[[cryfs]]]```/abc/def/woof.bar".

Last Update: Wed 01 Jan 2020 02:08:57 PM EAT