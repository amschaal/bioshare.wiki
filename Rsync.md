#Overview
One of the major problems that Bioshare aims to solve is sharing large files. While browsing, downloading, and uploading fewer, smaller files over the web works, it isn’t very efficient. As an alternative approach, Bioshare offers the use of the rsync command to transfer files to and from a Share. Rsync is a utility that runs on the command line which is generally available on Mac or Linux, and may also be installed on Windows.

Advantages of rsync over standard methods that use HTTP are:
* Efficiency: Only new or modified files are transferred.
* When a transfer fails, rsync can be rerun, and only untransferred files will be downloaded/uploaded.

In order to use rsync, users must upload their RSA SSH public key. This can be done in the Bioshare interface from Account->SSH Keys. More information on how to generate SSH keys and how to use rsync to come…

#SSH Keys
Using SSH keys allows secure communication (via rsync in this case) with Bioshare without the need for a password. All that is needed is a private/public key pair. The public key is what must be uploaded to Bioshare.
##Generating RSA Keys
###Linux
Check to see if you already have an RSA SSH key:
```
    cd ~/.ssh
    ls
```
If you do not already have a key named id_rsa.pub, run the following command:
```
    ssh-keygen -t rsa -C “your_email@example.com”
```
It is recommended that you enter a passphrase to protect your key. Once you have a id_rsa.pub file, in Bioshare, go to Account->SSH Keys and upload this key. Once you have successfully uploaded your public key, you should be able to run rsync commands such as:
```
    rsync -vrz bioshare@bioshare.bioinformatics.ucdavis.edu:/012345678912345/ /local/destination/folder
```
Note that in order to upload via rsync, you must have both write and delete permissions for that share. Downloading via rsync only requires download permissions.