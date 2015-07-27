**If you find yourself needing to compile Conky from source, either because you want to use the latest version, or because, like me, you found that your Linux distro did not have Conky with the Lua bindings necessary to display data curves (often referred to as "rings" or "clock rings" or "conky rings"), here is a quick description of how to do so.**

(*I may expand upon this wiki at a future date, with more details, but this should be enough to get you started.*)

In order to use Conky with Lua, Conky must be built with Lua bindings for Cairo and imlib2.

To begin, you will need to install both the lua development and lua 5.1 development packages. Your best means of installing these first two packages is through your Linux distro's package manager.  

On Void Linux, these packages are named *lua-devel* and *lua51-devel*, respectively.  
On Arch Linux, the naming convention is quite similar, IIRC.  

If your package manager does not have both packages, you will need to roll up your sleeves and compile them from source, being careful to avoid any conflicts. 

Installing the next two packages required is best done by compiling from source.  
The next two packages to install are [*tolua*](https://github.com/LuaDist/tolua) and [*tolua++*](https://github.com/LuaDist/toluapp) (also referred to by *toluapp*).  
These two packages are used directly by Conky, at compile time, to build the required Lua bindings.

Links to the source code for the two dependencies, as well as for the latest version of Conky, are repeated at the bottom of this page.

Here's a breakdown of the requirements, with side notes (from higher to lower level):

Conky (requires tolua++, tolua, MUST use lua51-devel to build the lua-bindings)  
tolua++ (aka, toluapp, requires tolua and lua51-devel)  
tolua (requires lua-devel)  
lua-devel  
lua51-devel
 
And, here's a bit of a diagram:
```
          conky  
        /   |   \  
 tolua++ ---|---> tolua                
    |       |       |  
    |       |   lua-devel  
    |       |                 
   lua51-devel  
```
To make this work, you'll edit two config files (one each, within the tolua++ and conky sources) before compile.  
(tolua detects, and configures itself for, the most recent lua package available.)

In the tolua++ (toluapp) project source, you'll need to replace the contents of _config_linux.py_, like so:  

```
## This is the linux configuration file
# use 'scons -h' to see the list of command line options available

# Compiler flags (based on Debian's installation of lua)
CCFLAGS = ['-I/usr/include/lua5.1', '-ansi', '-Wall', '-fPIC']

# this is the default directory for installation. Files will be installed on
# <prefix>/bin, <prefix>/lib and <prefix>/include when you run 'scons install'
#
# You can also specify this directory on the command line with the 'prefix'
# option
#
# You can see more 'generic' options for POSIX systems on config_posix.py

prefix = '/usr/local'
LIBS = ['lua5.1', 'dl', 'm']

```

In the conky project source, you'll need to edit _cmake/ConkyPlatformChecks.cmake_, line 254, like so:

```
pkg_search_module(LUA REQUIRED lua5.1 lua-5.1)
```  

Configuration options for conky can be viewed and modified via ccmake.
I enabled the following options, in addition to what was already enabled:  

```
BUILD_IMLIB2
BUILD_LUA_CAIRO                                                                                                                                                                                                
BUILD_LUA_IMLIB2                                                                                                                                                                                             
BUILD_LUA_RSVG
BUILD_XDBE
BUILD_XSHAPE
```

One more thing to note, as of the most recent version of Conky: the config file (conkyrc) uses lua syntax.  
That was the only additional catch I encountered.

Conky source is here: https://github.com/brndnmtthws/conky  
tolua source is here: https://github.com/LuaDist/tolua  
tolua++ source is here: https://github.com/LuaDist/toluapp