# duplicatefinder.pl
This script finds duplicated entries in checksum DBs created with my "Checksum Database Creator".
To use it simply call:

perl dupfind.pl -d database.db -o duplicates.txt
(I guess your checksum DB is called database.db).

This script has been tested on Linux and on Windows using Cygwin+Cygwin-Perl.
If you have any problems on Cygwin please double-check that you use the current Cygwin-Version and that you really call the cygwin-perl interpreter (check with perl --version, there should be something like "cygwin-thread-multi" in the output. If you see something like "provided by ActiveState" then you are running the wrong Perl!)

