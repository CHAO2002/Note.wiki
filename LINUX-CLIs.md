# Instruction

## Dictionary Related
1. `pwd` The command will return an absolute (full) path, which is basically a path of all the directories that starts with a forward slash (/).

2. `cd` To navigate through the Linux files and directories
* `cd ..` to move one directory up
* `cd` to go straight to the home folder
* `cd-` to move to your previous directory

3. `ls` view the contents of a directory.
* `ls -R` list all the files in the sub-directories as well
* `ls -a` will show the hidden files
* `ls -al` will list the files and directories with detailed information like the permissions, size, owner, etc.

## Action Related
1. `cp [filename] [destination]` copy files from the current directory to a different directory.

2. `mv` to move files, although it can also be used to rename files.

3. `mkdir` make a new directory.

4. `rmdir` delete a directory, but only allows you to delete empty directories.

5. `rm` delete directories and the contents within them.
* `rm -r` delete the directory — as an alternative to rmdir.
* `rm -rf` delete a directory no matter there is file in it.

***Be very careful with this command and double-check which directory you are in. This will delete everything and there is no undo.**

6. `touch` create a blank new file through the Linux command line.

## Permission Related
1. `sudo` Short for “SuperUser Do”, this command enables you to perform tasks that require administrative or root permissions.

***Need to be installed before using**

2. `chmod [options] [permissions] [filename]` used to change the read, write, and execute permissions of files and directories.
* `-R, --recursive` Change files and directories recursively.
* The letters u, g, and o stand for "user", "group", and "other".
* The letters "r", "w", and "x" stand for "read", "write", and "execute".
* Permission also can show as number: 4 stands for "read"; 2 stands for "write"; 1 stands for "execute", and 0 stands for "no permission."

3. `chown` change or transfer the ownership of a file to the specified username.

## Search Related

1. `locate` just like the search command in Windows.
* `locate -i` search with case-insensitive.

To search for a file that contains two or more words, use an asterisk (*).

2. `find [target route] [filename]` locate files within a given directory.

3. `grep [keyword] [filename]` lets you search through all the text in a given file.

## Others
1. `ping [ip address]` check your connectivity status to a server.

2. `wget [url]` download files from the internet.

3. `echo [string] >> [filename]` move some data into a file.

4. `zip` compress your files into a zip archive.

5. `unzip` extract the zipped files from a zip archive.

***

## Reference
* [hostinger Linux commands](https://www.hostinger.com/tutorials/linux-commands)
* [chmod tutorial](https://www.computerhope.com/unix/uchmod.htm)