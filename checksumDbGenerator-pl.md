# checksumDbGenerator.pl
This script creates a checksum database.
The checksum is MD5, the file format looks like this:
checksum|filename

Please note: This script will ignore modified files. It only computes NEW files (either really new or renamed).

To run this script you have to create a list of files which will get md5-sumed.
You can do this using the GNU find commandline tool available on linux or in cygwin on Windows:
find /my/path/ -type f > file.lst

Now you can call the script like this:
perl genchksumdb.pl -d database.db -i file.lst

This script has been tested on Linux and on Windows using Cygwin+Cygwin-Perl.
If you have any problems on Cygwin please double-check that you use the current Cygwin-Version and that you really call the cygwin-perl interpreter (check with perl --version, there should be something like "cygwin-thread-multi" in the output. If you see something like "provided by ActiveState" then you are running the wrong Perl!)
