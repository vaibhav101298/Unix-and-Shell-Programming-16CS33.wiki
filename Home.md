![](https://github.com/vaibhav101298/Unix-and-Shell-Programming-16CS33/blob/master/PSX_20180925_224836.jpg)![](https://github.com/vaibhav101298/Unix-and-Shell-Programming-16CS33/upload/master)
****Welcome to the Unix-and-Shell-Programming-16CS33 wiki!


COMMAND NAME:        usermod


COMMAND DESCRIPTION: The usermod command modifies the system account files to reflect the
                     changes that are specified on the command line.


OPTION NAME:         -s , -U 


OPTION DESCRIPTION:


-s  :                The user login shell can be changed or defined during user creation with useradd command or changed 
                     with 'usermod' command using option '-s' (shell).The name of the user's new login shell. Setting this 
                     field to blank causes the system to select the default login shell.


OUTPUT  :            ![](https://github.com/vaibhav101298/Unix-and-Shell-Programming 
                     16CS33/blob/master/PSX_20180925_145703.jpg)


-U  :                The ‘-U‘ option is used to unlock any locked user, this will remove the ! before the encrypted 
                     password.Unlock a user's password. This removes the '!' in front of encrypted password. You can't use 
                     this option with -p or -L.
                      Note:if you wish to unlock the account (not only access with a password), you should also set the 
                           EXPIRE_DATE (for example to 99999, or to the EXPIRE value from /etc/default/useradd).

