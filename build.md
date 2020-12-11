# Building the compiler from scratch

## Cloning the repo
```sh
git clone --recursive https://github.com/dparo/dpcc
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

After you have the dependencies run

```sh
mkdir -p build
pushd build
cmake ../
cmake --build ./ --config Release
popd
```

The compiler will then be placed in `run_tree/bin/dpcc`

##  Installing the dependencies in Ubuntu 20.10

```sh
sudo apt install gcc cmake make flex bison
```

## Installing the dependencies in Ubuntu 20.04, Ubuntu 18.10, Ubuntu 18.04 or possibly even lower

```sh
# Then install other stuff as usual
sudo apt install gcc cmake make flex bison

# Get the latest Bison since the one provided in APT is not recent enough
wget 'https://launchpad.net/ubuntu/+source/bison/2:3.7+dfsg-1/+build/19640339/+files/bison_3.7+dfsg-1_amd64.deb'
sudo dpkg -i ./bison_3.7+dfsg-1_amd64.deb
```


## Installing the dependencies in MacOsX
Assuming that you have homebrew and GCC/Clang compiler you can do

```sh
brew install cmake flex bison
```


