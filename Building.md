**Requirements:**
 - V8 version 4.3.61.23
 - Boost FileSystem and asio

**Windows**
 - Microsoft Visual Studio 2013 (Community Edition is free)

**Linux**
 -  GCC >= 4.6

**V8 Building**

Follow the instructions https://developers.google.com/v8/build for your OS. (Note on Windows you just need to generate the Visual Studio project files as we will include them in our solution ).
( On linux you will need to make sure you build a static ia32 build )

**Boost Building**

Download boost into the deps/ folder then build with the following command

` ./b2 --with-system --with-filesystem --with-thread --with-date_time --with-regex --with-serialization address-model=32 architecture=x86 cflags=-m32 cxxflags=-m32 threading=multi instruction-set=i686 runtime-link=static link=static stage`

**samp.js Building**

Linux: There is a makefile in the src directory. Just run `make`

Windows: There is a Visual Studio Solution you can open