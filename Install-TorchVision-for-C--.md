Certainly. Below is the markdown code for the entire blog post you provided:

```plaintext
# Torch and Torchvision C++ Installation and Debugging on Linux

## Introduction
In this tutorial we are going to install Torch and Torchvision C++ libraries on a Linux machine to debug a function that is not written in Python but in C++. Because our function of interest is written in C++ and not in Pytorch, we cannot debug it from the Python API to Torchvision and thus we need to dive into the C++ code. If you want to know more about how Python and C++ link and how C++ code is called from Python you can refer to my previous article [here](https://medium.com/towards-data-science/calling-c-code-from-python-with-ctypes-module-58404b9b3929).

## Torch Installation
First of all we need to download the Torchlib C++ library, that provides binary distributions of all headers and libraries needed to use Torch. This can be done from the official PyTorch website [here](https://pytorch.org/get-started/locally/). I selected the following configuration for the download:

Image by Author — Figure 1

Then we create a new folder for the project, place there the .zip folder we have just downloaded and unzip it there.

```bash
mkdir torchinstall
unzip libtorch-cxx11-abi-shared-with-deps-1.13.1+cpu.zip
```

From here we will refer to the [official documentation](https://pytorch.org/cppdocs/installing.html) of Torch in order to compile and build files that depend on Torch library.
First of all let’s create two files:

- `main.cpp` — C++ file where we will write some code to make sure we can use the install Torch library and it’s working on our machine
- `CMakeLists.txt` — a text file containing instructions for CMake tool to generate and build files
- And a build folder where our compiled main.cpp file will be stored

```bash
touch main.cpp
touch CMakeLists.txt
```

`main.cpp` file will contain the following code:

```cpp
// import libraries 
#include <iostream>
#include <torch/torch.h>

int main(){
  torch::manual_seed(0); // set manual seed
  torch::Tensor x = torch::randn({2,3}); // create torch random tensor
  std::cout << x;
}
```

`CMakeLists.txt` file will contain the following:

```plaintext
cmake_minimum_required(VERSION 3.0)
# project name
project(debugfunc)

# define path to the libtorch extracted folder
set(CMAKE_PREFIX_PATH /home/alexey/Desktop/torchinstall/libtorch)

# find torch library and all necessary files
find_package(Torch REQUIRED)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${TORCH_CXX_FLAGS}")

# executable to add that we want to compile and run
add_executable(debugfunc main.cpp)
# link torch libraries to our executable
target_link_libraries(debugfunc "${TORCH_LIBRARIES}")
set_property(TARGET debugfunc PROPERTY CXX_STANDARD 14)
```

```bash
# create build folder
mkdir build
```

Now we have everything ready to compile, build and run our main.cpp file.

```bash
# go into the build folder
cd build
# compile main.cpp file
cmake ..
# build it
make
# run the built file
./debugfunc
```

If everything was done correctly, you should see the following output:

Image by Author — Figure 2

Congratulations, you can now build and run files that use torch C++ library! Next step is to install torchvision C++ library.

## Torchvision Installation
Let’s go back to our Desktop directory and create another folder called torchvision. First of all download as zip torchvision C++ library from [here](https://github.com/pytorch/vision) , place it into out torchvision directory and unzip. After that we go into the unzipped folder vision-main, create a build directory and open CMakeLists.txt file in the vision-main to amend and add some things.

```bash
mkdir torchvision
unzip vision-main.zip
cd vision-main
mkdir build
```

The final version of the CMakeLists.txt file looks like below for me. I added CMAKE_PREFIX_PATH and turned off all the options like WITH_CUDA, WITH_PNG, WITH_JPEG and USE_PYTHON.

After that we go into the build folder, and compile, build and install the library.

```bash
cd build
cmake ..
make
sudo make install
```

If you didn’t see any errors (warnings are not errors!) then everything should be fine. Now let’s test that we can import the torchvision library in a project. Go back to the torchinstall folder into main.cpp and CMakeLists.txt files and amend them as follows:

`main.cpp` we import torchvision library

```cpp
#include <iostream>
#include <torch/torch.h>
#include <torchvision/vision.h>

int main(){
  torch::manual_seed(0);
  torch::Tensor x = torch::randn({2,3});
  std::cout << x;
}
```

```plaintext
cmake_minimum_required(VERSION 3.0)
project(debugfunc)

set(CMAKE_PREFIX_PATH /home/alexey/Desktop/torchinstall/libtorch)

find_package(Torch REQUIRED)
find_package(TorchVision REQUIRED)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${TORCH_CXX_FLAGS}")

add_executable(${PROJECT_NAME} main.cpp)
target_compile_features(${PROJECT_NAME} PUBLIC cxx_range_for)
target_link_libraries(${PROJECT_NAME} TorchVision::TorchVision)
set_property(TARGET ${PROJECT_NAME} PROPERTY CXX_STANDARD 14)
```

Now compile, build and run as before:

```bash
# compile main.cpp file
cmake ..
# build it
make
# run the built file
./debugfunc
```

You should see no errors and again the same tensor output:

![image](https://github.com/Gaurang-1402/NYU-RoboMaster-Capstone-demos/assets/71042887/7917a053-5ba2-4570-ac61-378c4d8560e3)

Cool, we have installed now Torchvision library as well!
```
