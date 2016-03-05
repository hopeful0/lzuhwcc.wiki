# How about the structure
This project include 4 units.
## git
Files in this unit will be create and edit automatic by the git([README.md](https://github.com/hopeful0/lzuhwcc/blob/master/README.md) except).
## source
The directory "future_net" stores the source codes of this project.
## test
The directory "test" stores the instance of problem.It can be used to check the answer of this project.
## bin
The directory "bin" stores the executable file of this project.The way to execute it will be shown later. 
# How to compile
It is essential to download the SDK from the [codecrafe](http://codecraft.huawei.com/).  
Then decompress this .zip file and get the directory "SDK-gcc".  
`$ cd SDK-gcc`  
Read the "readme.txt" to be familar with the SDK.  
Copy the source unit to the "SDK-gcc" directory.  
`$ cp ~/lzuhwcc/future_net ./`  
Fix your "Makefile" in the "build" directory.  
`$ cd build/`  
`$ nano Makefile`  
`change the path of CMAKE_SOURCE_DIR and CMAKE_BINARY_DIR`  
Copy the lib file to the "lib" directory.  
`$ cd ../`  
`$ cp lib/64/lib_io.a lib/`  
or    
`$ cp lib/32/lib_io.a lib/`  
compile the project  
`$ cd build/`  
`$ sudo make`  
# How to run
see the "readme.txt" in SDK