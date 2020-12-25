# Building the compiler from scratch

## Cloning the repo
```sh
git clone --depth 1 https://github.com/dparo/dpcc
```

## Getting the dependencies
The most notable dependencies for building the compiler are

- Unix/Posix environment
- GCC or CLANG compiler
- CMake build system
- Flex
- Bison>=3.6

Please refer in the following sections on how you can install
these dependencies for your system

- Dependencies for [Ubuntu 20.10](#installing-the-dependencies-in-ubuntu-2010)
- Dependencies for [Ubuntu 20.04 or lower](#installing-the-dependencies-in-ubuntu-2004-or-lower)
- Dependencies for [Mac OS](#installing-the-dependencies-in-mac-os-x)

After you have the dependencies and you're cd-ed to this project directory run:

```sh
mkdir -p build
pushd build
cmake --configure Release ../
cmake --build ./ --config Release
popd
```

The compiler will then be placed in `run_tree/bin/dpcc`

##  Installing the dependencies in Ubuntu 20.10

```sh
sudo apt install gcc cmake make flex bison
```

## Installing the dependencies in Ubuntu 20.04 or lower

```sh
# Install the usual stuff
sudo apt install gcc cmake make flex bison

# Get the latest Bison since the one provided in APT is not recent enough
wget 'https://launchpad.net/ubuntu/+source/bison/2:3.7+dfsg-1/+build/19640339/+files/bison_3.7+dfsg-1_amd64.deb'
sudo dpkg -i ./bison_3.7+dfsg-1_amd64.deb
```


## Installing the dependencies in Mac Os X
Assuming that you have homebrew and GCC/Clang compiler you can do

```sh
brew install cmake flex bison
```


