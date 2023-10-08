libtorch CPU version --> libtorch-cxx11-abi-shared-with-deps-2.1.0+cpu.zip
https://download.pytorch.org/libtorch/cpu/libtorch-cxx11-abi-shared-with-deps-2.1.0%2Bcpu.zip


![image](https://github.com/Gaurang-1402/NYU-RoboMaster-Capstone-demos/assets/71042887/f593f3ba-7b72-407b-a277-390fa83b70ac)


The two links provided correspond to different Application Binary Interfaces (ABIs) for LibTorch: the pre-C++11 ABI and the C++11 ABI. The ABI is a standard for binary interaction in computer software, and a change in ABI can break binary compatibility between software components.

1. **Pre-C++11 ABI:** 
   - If you are working with older codebases or libraries compiled with a pre-C++11 ABI, you should choose this version. 
   - This version is more compatible with older C++ standards and libraries.

2. **C++11 ABI:** 
   - If you are working on newer projects or using newer libraries compiled with a C++11 or later ABI, this is the version you should choose.
   - This version is more suited to modern C++ standards and libraries.

Your choice depends on the other libraries and codebases you will be interacting with. Go with the C++11 ABI version of LibTorch.


### Install it at /home/<user_name>

Setting up LibTorch for C++ development on Ubuntu involves several steps. Here’s a breakdown of the process:

1. **Download LibTorch:**
   - Visit the [PyTorch official website](https://pytorch.org/).
   - Navigate to the "Install" section.
   - Select the appropriate settings for your system (e.g., PyTorch Build: Stable, Your OS: Linux, Package: LibTorch, Language: C++).
   - Click on the download link to get the zip file containing LibTorch.

2. **Extract LibTorch:**
   - Once the zip file is downloaded, extract it to a directory of your choice. For example, you might extract it to `~/libtorch`.

```bash
unzip libtorch.zip -d ~/libtorch
```

3. **Set Up Your Development Environment:**
   - You'll need a build system to compile and link your code. [CMake](https://cmake.org/) is a good choice.
   - Install CMake and a C++ compiler if you don’t have them installed already.

```bash
sudo apt-get install cmake g++
```

4. **Create a New Project:**
   - Create a new directory for your project, and inside that directory, create two subdirectories: `src` and `build`.
   - In the `src` directory, create a file named `CMakeLists.txt` and a file for your C++ code, say `main.cpp`.

5. **Configure CMake:**
   - In `CMakeLists.txt`, specify the minimum required version of CMake, your project name, and where to find the LibTorch package configuration file.
   - Also specify your executable and target libraries.



```cmake

cmake_minimum_required(VERSION 3.0 FATAL_ERROR)
cmake_policy(SET CMP0057 NEW)
project(camera_architecture)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

list(APPEND CMAKE_PREFIX_PATH "~/libtorch/share/cmake/Torch")

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(cv_bridge REQUIRED)
find_package(OpenCV REQUIRED)
find_package(Torch REQUIRED)

set(CMAKE_CXX_STANDARD 17)

# Add your nodes
add_executable(camera_publisher src/camera_publisher.cpp)
ament_target_dependencies(camera_publisher rclcpp sensor_msgs cv_bridge OpenCV)

add_executable(image_display src/image_display.cpp)
ament_target_dependencies(image_display rclcpp sensor_msgs cv_bridge OpenCV)

target_link_libraries(image_display "${TORCH_LIBRARIES}")

install(TARGETS
  camera_publisher
  image_display
  DESTINATION lib/${PROJECT_NAME}
)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  set(ament_cmake_copyright_FOUND TRUE)
  set(ament_cmake_cpplint_FOUND TRUE)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()

```

6. **Write Your Code:**
   - In `main.cpp`, include the necessary headers and write your code.

```cpp
#include <torch/torch.h>
#include <iostream>

int main() {
    torch::Tensor tensor = torch::rand({2, 3});
    std::cout << tensor << std::endl;
}
```

7. **Build Your Project:**
   - From your project directory, navigate to the `build` directory and run `cmake` and `make` to build your project.

```bash
cd build
cmake ..
make
```

8. **Run Your Executable:**
   - Once the build process is complete, you can run your executable from the `build` directory.

```bash
./main
```

This setup should get you started with LibTorch in C++ on Ubuntu. Ensure that the paths and filenames match your system configuration and project structure.

