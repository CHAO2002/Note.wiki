# Instruction

## APT

APT (Advanced Package Tool) is the command line tool to interact with the packaging system. There is already dpkg commands to manage it. But APT is a more friendly way to handle packaging. You can use it to find and install new packages, upgrade packages, remove the packages etc.

1. `apt-get update` apt actually works on a database of available packages. If the database is not updated, the system won’t know if there are any newer packages available. This is why updating the repository should be the first thing to do in in any Linux system after a fresh install.

2. `apt-get upgrade` Once you have updated the package database, you can now upgrade the installed packages. The most convenient way is to upgrade all the packages that have available updates.

3. `apt-get install [OPTIONS] [package_name]...` install specific package.
* `--no-upgrade` install specific package without upgrading.
* `-y` skip the asking while installing
* `apt-get install [package_name]=[version_number]` install package with specific version.

4. `apt-get remove [package_name]` remove specific package.

5. `apt-cache policy [package_name]` show the pinning priorities for all available versions and sources of a given package.

6. `apt-cache search [search term]` searching for packages.

7. `apt-cache show [package_name]` know more about a package before installing or removing it.

8. `apt list --installed` see all the installed packages on the system with installed option.

9. `apt-get clean` clean clears out the local repository of retrieved package files.

10. `apt-get autoclean` Like clean, autoclean clears out the local repository of retrieved package files. The difference is that it only removes package files that can no longer be downloaded, and are largely useless.

10. `apt-get autoremove` is used to remove packages that were automatically installed to satisfy dependencies for some package and that are no more needed.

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

2. `mv [filename] [destination]` to move files, although it can also be used to rename files.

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

## SED
`sed OPTIONS... [SCRIPT] [INPUTFILE...] `

* SED is a powerful text stream editor. Can do insertion, deletion, search and replace(substitution).
* SED command in unix supports regular expression which allows it perform complex pattern matching.
* More detailed please see the last one of references.

***

## References
* [apt command guide](https://itsfoss.com/apt-command-guide/)
* [apt vs apt-get](https://itsfoss.com/apt-vs-apt-get-difference/)
* [difference between autoclean/autoremove/clean](https://askubuntu.com/questions/3167/what-is-difference-between-the-options-autoclean-autoremove-and-clean)
* [hostinger Linux commands](https://www.hostinger.com/tutorials/linux-commands)
* [chmod tutorial](https://www.computerhope.com/unix/uchmod.htm)
* [SED command in Linux](https://www.geeksforgeeks.org/sed-command-linux-set-2/?ref=lbp)