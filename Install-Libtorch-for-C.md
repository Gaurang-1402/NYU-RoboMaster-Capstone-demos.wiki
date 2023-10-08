libtorch CPU version --> libtorch-cxx11-abi-shared-with-deps-2.1.0+cpu.zip
https://download.pytorch.org/libtorch/cpu/libtorch-cxx11-abi-shared-with-deps-2.1.0%2Bcpu.zip


![image](https://github.com/Gaurang-1402/NYU-RoboMaster-Capstone-demos/assets/71042887/f593f3ba-7b72-407b-a277-390fa83b70ac)


Install it at /home/<user_name>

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
project(custom_name)

list(APPEND CMAKE_PREFIX_PATH "~/libtorch/share/cmake/Torch")
find_package(Torch REQUIRED)

add_executable(main src/main.cpp)
target_link_libraries(main "${TORCH_LIBRARIES}")
set_property(TARGET main PROPERTY CXX_STANDARD 14)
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

\n
**Q1:** What are the advantages of using LibTorch for machine learning projects in C++ compared to other libraries like TensorFlow or Dlib?
\n
**Q2:** How can I integrate other libraries or tools like OpenCV with LibTorch in my C++ project?
\n
**Q3:** Are there any IDEs or tools that can streamline the development process when working with LibTorch in C++ on Ubuntu?
\n