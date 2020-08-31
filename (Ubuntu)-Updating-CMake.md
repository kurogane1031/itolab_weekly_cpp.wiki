Sometimes it is necessary to use latest package version, especially when using Ubuntu. Take `cmake` in `Ubuntu 18.04` for example. The problem is, running `sudo apt install cmake` will install version `3.10` (I call it system default version) instead of `3.18` (up to this wiki is written, `cmake` up-to-date version is `3.18`). When we run `sudo apt update && sudo apt upgrade` it doesn't update `cmake`.

Again, I'm not a fan of overwriting the system default version. So I need to build it from source, then append the path in `~./zshrc` or `~/.bashrc`.

## Compiling `CMake`
First we need to download [CMake](https://cmake.org/download/). I'm choosing `Platform` > `Unix/Linux Source (has \n line feeds)` in my case. Extract them in our designated folder. For example: 

```
~/.program_files/cmake-3.18-source/
```

Please be noted that I'm using the latest version of GCC/G++. Go [here](https://github.com/kurogane1031/itolab_weekly_cpp/wiki/(Ubuntu)-Updating-GCC-G---compiler) if you don't know how. Back to our extracted `CMake` source folder. I want to build `cmake` with `cmake-gui`, with `-O2` flag and a custom folder. So I need to run the following

```
cd ~/.program_files/cmake-3.18-source/
env CC=gcc CXX=g++ ./bootstrap --qt-gui -- -DCMAKE_INSTALL_PREFIX=~/.program_files/cmake-3.18 -DCMAKE_BUILD_TYPE:STRING=Debug
make -j4
make install
```
This will install our `cmake` binary into `~/.program_files/cmake-3.18`. If build and install successfully, you can delete `~/.program_files/cmake-3.18-source` folder.

## Adding Custom directory to path.
If you leave your installation as is, you need to link your cmake to the folder as follow `~/.program_files/cmake-3.18/bin/cmake .` everytime you're using cmake, that this might be annoying sometimes. Let's add the path to our `~/.zshrc` or `~/.bashrc` file. Just use any text editor you like.
```
gedit ~/.zshrc
```
In at the bottom of the file, add the following

```
export CM_PATH="~/.program_files/cmake-3.18"
PATH=$CM_PATH/bin:$PATH
```
Save your file, and exit. Restart your terminal.
Then try check your current `cmake` version by running `cmake --version`.

### Note
Please be noted that if you're writing your path like this
```
PATH=$PATH:$CM_PATH/bin
```
Your `cmake` will be using system default version.