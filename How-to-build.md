## Linux
Requires git, gcc, make
<pre>
git clone https://github.com/illumine/raw-cloner
cd raw-cloner/src
make
make install

make copydisk
</pre>


## Windows - build with DDM-GCC

You can download Bloodshed DEV C++ tool from https://sourceforge.net/projects/orwelldevcpp/


This is a new and improved fork of Bloodshed Dev-C++ IDE with build in compiler TDM-GCC 4.9.2 32/64bit (very old) that offers very cool features.


Then, download the latest TDM-GCC compiler from https://jmeubank.github.io/tdm-gcc/download/ 


Install the latest TDM-GCC compiler inside the directory of Dev-C++ , for me it is `C:\Program Files (x86)\Dev-Cpp\TDM-GCC`


Install the newest TDM-GCC compiler in  Bloodshed DEV C++  by navigating to `Tools --> Compiler Options --> Select + Add compiler set by folder`
like the following picture shows:


![Adding TDM GCC in Dev-C++ IDE](https://github.com/illumine/raw-cloner/blob/main/img/add-tdm-gcc.png)


Restart the  Bloodshed DEV C++ for changes to take effect, create a new project 

![Adding the new project with the C compiler](https://github.com/illumine/raw-cloner/blob/main/img/new-project.png)

and add [the source files to it](src/)


You can compile it by opening menu `Execute --> Rebuild All`

If you want to use only the binaries, I have prepared the 64-bit version of it here
