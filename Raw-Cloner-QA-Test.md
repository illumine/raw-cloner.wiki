Team: Minos Saltiel

Minos, this is your page, you can write here whatever you want


# Test Cases



Date 28 Oct 2022, 11:45 

Target Program: copydisk.c

Target Test Case: build with make

Problems: Compilation Errors cannot make cannot create executable file

<pre>
sudo make 
gcc -c rawcloner.c -o rawcloner.o 
rawcloner.c: In function ‘copy_to_image’:
rawcloner.c:494:33: warning: ‘%s’ directive writing up to 8191 bytes into a region of size 8180 [-Wformat-overflow=]
  494 |       sprintf(msg, "Destination %s opened for writing. File descriptor is %d.", current_image_chunk_name, fdo);
      |                                 ^~                                              ~~~~~~~~~~~~~~~~~~~~~~~~
rawcloner.c:494:7: note: ‘sprintf’ output between 55 and 8256 bytes into a destination of size 8192
  494 |       sprintf(msg, "Destination %s opened for writing. File descriptor is %d.", current_image_chunk_name, fdo);
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
rawcloner.c:491:40: warning: ‘%s’ directive writing up to 8191 bytes into a region of size 8173 [-Wformat-overflow=]
  491 |       sprintf(msg, "Error opening file %s for write.", current_image_chunk_name);
      |                                        ^~              ~~~~~~~~~~~~~~~~~~~~~~~~
rawcloner.c:491:7: note: ‘sprintf’ output between 31 and 8222 bytes into a destination of size 8192
  491 |       sprintf(msg, "Error opening file %s for write.", current_image_chunk_name);
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
gcc -c logger.c -o logger.o 
gcc -c user-options.c -o user-options.o 
gcc -c raw-io.c -o raw-io.o 
gcc -c util.c -o util.o 
gcc -c stats.c -o stats.o 
gcc rawcloner.o  user-options.o raw-io.o logger.o util.o stats.o -o raw-cloner readtest 
gcc: error: readtest: No such file or directory
make: *** [Makefile:23: raw-cloner] Error 1


=====================================Kernel Version ===========================================================
Linux mypc 5.15.0-52-generic #58~20.04.1-Ubuntu SMP Thu Oct 13 13:09:46 UTC 2022 x86_64 x86_64 x86_64 GNU/Linux

===============================================================================================================

           
======================================GCC version =============================================================

gcc --version
gcc (Ubuntu 9.4.0-1ubuntu1~20.04.1) 9.4.0
Copyright (C) 2019 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

==============================================================================================================
</pre>

