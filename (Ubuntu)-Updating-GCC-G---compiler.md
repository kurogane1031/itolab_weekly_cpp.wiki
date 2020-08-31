By default, Ubuntu comes with default gcc and g++ installed. For example, in Ubuntu `18.04`, if we run `g++ -version`, we will get the following output in the terminal
```
g++ (Ubuntu 7.5.0-2ubuntu1~18.04) 7.5.0
```
It is *not recommended* to overwrite this. 

However, the problem is, when we run *cmake* commands, it will configure our code with the preinstalled g++ header. But thankfully, we can solve this without having to overwrite or purge the preinstalled gcc/g++.

## Changing gcc/g++ version in Ubuntu
First we need to install build essential package.
```sudo apt install build-essential```

Next, at least for Ubuntu 18.04, g++-10 is not avaiable to be downloaded directly. To download them, we need to add external repository.
```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
```

Once update complete, we can install g++-10 using the following command. gcc-10 by default will be included in the installation
```
sudo apt install g++-10
```

Finally, we need to link the gcc/g++ into our `build-essential` package. We can do that as follow
```
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 7
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 7
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 10
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-10 10
```

Finally, we are ready to easily switch our g++ version. We do this by running the following command in the terminal.
```sudo update-alternatives --config g++ ```

Then select the version that we want. For my case, since I've install g++-8 and g++-10, I'm now have 3 g++ version to be choosen.
```
  Selection    Path             Priority   Status
------------------------------------------------------------
* 0            /usr/bin/g++-10   10        auto mode
  1            /usr/bin/g++-10   10        manual mode
  2            /usr/bin/g++-7    7         manual mode
  3            /usr/bin/g++-8    8         manual mode

Press <enter> to keep the current choice[*], or type selection number:
```

The same need to be done for gcc
```sudo update-alternatives --config gcc ```
```
There are 3 choices for the alternative gcc (providing /usr/bin/gcc).

  Selection    Path             Priority   Status
------------------------------------------------------------
* 0            /usr/bin/gcc-10   10        auto mode
  1            /usr/bin/gcc-10   10        manual mode
  2            /usr/bin/gcc-7    7         manual mode
  3            /usr/bin/gcc-8    8         manual mode

Press <enter> to keep the current choice[*], or type selection number: 
```

To confirm the changes, check the version of both of them using 
```
gcc --version
g++ --version
```