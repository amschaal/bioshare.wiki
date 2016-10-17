# About
[Wget](https://www.gnu.org/software/wget/) is a tool widely available on Mac and Linux systems.  It facilitates in downloading files from HTTP(s) and (S)FTP sources from the command line.  It is a useful tool because in addition to being able to download large numbers of files with a single command, it also supports resuming interrupted file downloads.
## Wget on Bioshare
Bioshare makes the use of Wget easier in 2 ways:
* It creates a directory listing of files that Wget can recursively download.
* It generates the Wget command necessary for downloading an entire directory, complete with session based authentication tokens. 
## Using Wget
If you already have Wget installed, all you need to do is click on "Download via-> Wget" and commands for both Mac/Linux and Windows will be generated for the current directory.  Please note that the commands generated are to download ALL the files and directories recursively.