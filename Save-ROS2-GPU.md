i created main.cpp
```
#include <iostream>
#include <torch/torch.h>

int main() {
    torch::Tensor x = torch::randn({3,3}, torch::kCUDA);
    std::cout << x << "\n";
}
```
made cmakelists.txt
```
cmake_minimum_required(VERSION 3.0 FATAL_ERROR)
project(custom_name)

set(CMAKE_PREFIX_PATH /home/nyu_robomaster/Downloads/libtorch)

find_package(Torch REQUIRED)


# set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} #{TORCH_CXX_FLAGS}")

add_executable(main main.cpp)

target_link_libraries(main "${TORCH_LIBRARIES}")

set(CMAKE_CXX_STANDARD 17)
```
ran the following commands
```
nyu_robomaster@gaurang-legion:~/Desktop/test2$ export PATH=/usr/local/cuda/bin:$PATH
nyu_robomaster@gaurang-legion:~/Desktop/test2$ export CUDACXX=/usr/local/cuda/bin/nvcc
nyu_robomaster@gaurang-legion:~/Desktop/test2$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2023 NVIDIA Corporation
Built on Tue_Feb__7_19:32:13_PST_2023
Cuda compilation tools, release 12.1, V12.1.66
Build cuda_12.1.r12.1/compiler.32415258_0
nyu_robomaster@gaurang-legion:~/Desktop/test2$ cd build/
nyu_robomaster@gaurang-legion:~/Desktop/test2/build$ cmake ..
-- The C compiler identification is GNU 11.4.0
-- The CXX compiler identification is GNU 11.4.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Found CUDA: /usr/local/cuda (found version "12.1") 
-- The CUDA compiler identification is NVIDIA 12.1.66
-- Detecting CUDA compiler ABI info
-- Detecting CUDA compiler ABI info - done
-- Check for working CUDA compiler: /usr/local/cuda/bin/nvcc - skipped
-- Detecting CUDA compile features
-- Detecting CUDA compile features - done
-- Found CUDAToolkit: /usr/local/cuda/include (found version "12.1.66") 
-- Looking for pthread.h
-- Looking for pthread.h - found
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE  
-- Caffe2: CUDA detected: 12.1
-- Caffe2: CUDA nvcc is: /usr/local/cuda/bin/nvcc
-- Caffe2: CUDA toolkit directory: /usr/local/cuda
-- Caffe2: Header version is: 12.1
CMake Warning at /home/nyu_robomaster/Downloads/libtorch/share/cmake/Caffe2/public/cuda.cmake:185 (message):
  Failed to compute shorthash for libnvrtc.so
Call Stack (most recent call first):
  /home/nyu_robomaster/Downloads/libtorch/share/cmake/Caffe2/Caffe2Config.cmake:87 (include)
  /home/nyu_robomaster/Downloads/libtorch/share/cmake/Torch/TorchConfig.cmake:68 (find_package)
  CMakeLists.txt:6 (find_package)


-- USE_CUDNN is set to 0. Compiling without cuDNN support
-- USE_CUSPARSELT is set to 0. Compiling without cuSPARSELt support
-- Autodetected CUDA architecture(s):  8.6
-- Added CUDA NVCC flags for: -gencode;arch=compute_86,code=sm_86
-- Found Torch: /home/nyu_robomaster/Downloads/libtorch/lib/libtorch.so  
-- Configuring done
-- Generating done
-- Build files have been written to: /home/nyu_robomaster/Desktop/test2/build
nyu_robomaster@gaurang-legion:~/Desktop/test2/build$ make
[ 50%] Building CXX object CMakeFiles/main.dir/main.cpp.o
[100%] Linking CXX executable main
[100%] Built target main
nyu_robomaster@gaurang-legion:~/Desktop/test2/build$ ./main 
-1.3663 -0.5089 -0.0938
 0.8093  0.5289  0.8878
-0.3545 -0.5918  1.2934
[ CUDAFloatType{3,3} ]
```
```
i want to replicate it for ros2 in cpp, here is my code

#include <rclcpp/rclcpp.hpp>
#include <sensor_msgs/msg/image.hpp>
#include <cv_bridge/cv_bridge.hpp>
#include <opencv2/opencv.hpp>
#include <ament_index_cpp/get_package_share_directory.hpp>
#include <torch/torch.h> 

class VideoPublisher : public rclcpp::Node
{
public:
    VideoPublisher() : Node("video_publisher"), cap_(ament_index_cpp::get_package_share_directory("demo_cv") + "/videos/vid.mp4")
    {
        // Check and log GPU availability
        if (torch::cuda::is_available()) {
            RCLCPP_INFO(this->get_logger(), "GPU is available.");
        } else {
            RCLCPP_INFO(this->get_logger(), "GPU is not available.");
        }

        if (!cap_.isOpened()) {
            throw std::runtime_error("Failed to open video file");
        }

        publisher_ = this->create_publisher<sensor_msgs::msg::Image>("video", 10);
        timer_ = this->create_wall_timer(
            std::chrono::milliseconds(100),
            std::bind(&VideoPublisher::on_timer, this));
    }

private:
    void on_timer()
    {
        cv::Mat frame;
        cap_ >> frame;
        

        if (frame.empty()) {
            RCLCPP_INFO(this->get_logger(), "End of video stream");
            rclcpp::shutdown();
            return;
        }

        // Display the frame
        cv::imshow("Video Frame", frame);
        cv::waitKey(1);  // wait for 1 ms for any keyboard event

        auto msg = cv_bridge::CvImage(std_msgs::msg::Header(), "bgr8", frame).toImageMsg();
        publisher_->publish(*msg);
    }

    cv::VideoCapture cap_;
    rclcpp::Publisher<sensor_msgs::msg::Image>::SharedPtr publisher_;
    rclcpp::TimerBase::SharedPtr timer_;
};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared<VideoPublisher>());
    rclcpp::shutdown();
    return 0;
}

```

my cmake

```
cmake_minimum_required(VERSION 3.0 FATAL_ERROR)
cmake_policy(SET CMP0057 NEW)
project(demo_cv)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

enable_language(CUDA)

set(CMAKE_CUDA_COMPILER /usr/local/cuda/bin/nvcc)

list(APPEND CMAKE_PREFIX_PATH "~/Downloads/libtorch")

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(cv_bridge REQUIRED)
find_package(OpenCV REQUIRED)
find_package(Torch REQUIRED)
find_package(ament_index_cpp REQUIRED)
find_package(TorchVision REQUIRED)

set(CMAKE_CXX_STANDARD 17)

# Add your nodes
add_executable(image_publisher src/image_publisher.cpp)
ament_target_dependencies(image_publisher rclcpp sensor_msgs cv_bridge OpenCV ament_index_cpp)

add_executable(traditional_cv src/traditional_cv.cpp)
ament_target_dependencies(traditional_cv rclcpp sensor_msgs cv_bridge OpenCV)

add_executable(video_publisher src/video_publisher.cpp)
ament_target_dependencies(video_publisher rclcpp sensor_msgs cv_bridge OpenCV)

add_executable(deeplearning_cv src/deeplearning_cv.cpp)
ament_target_dependencies(deeplearning_cv rclcpp sensor_msgs cv_bridge OpenCV)

add_executable(comp_traditional_cv src/comp_traditional_cv.cpp)
ament_target_dependencies(comp_traditional_cv rclcpp sensor_msgs cv_bridge OpenCV)

target_link_libraries(traditional_cv "${TORCH_LIBRARIES}")
target_link_libraries(traditional_cv TorchVision::TorchVision)

target_link_libraries(deeplearning_cv "${TORCH_LIBRARIES}")
target_link_libraries(deeplearning_cv TorchVision::TorchVision)

target_link_libraries(comp_traditional_cv "${TORCH_LIBRARIES}")
target_link_libraries(comp_traditional_cv TorchVision::TorchVision)

target_link_libraries(video_publisher "${TORCH_LIBRARIES}")
target_link_libraries(video_publisher TorchVision::TorchVision)


install(TARGETS
  image_publisher
  traditional_cv
  deeplearning_cv
  video_publisher
  comp_traditional_cv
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

i ran the following commands

```
nyu_robomaster@gaurang-legion:~/Desktop/NYU_RoboMaster_Cpp_ws$ export PATH=/usr/local/cuda/bin:$PATH
nyu_robomaster@gaurang-legion:~/Desktop/NYU_RoboMaster_Cpp_ws$ export CUDACXX=/usr/local/cuda/bin/nvcc
nyu_robomaster@gaurang-legion:~/Desktop/NYU_RoboMaster_Cpp_ws$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2023 NVIDIA Corporation
Built on Tue_Feb__7_19:32:13_PST_2023
Cuda compilation tools, release 12.1, V12.1.66
Build cuda_12.1.r12.1/compiler.32415258_0
nyu_robomaster@gaurang-legion:~/Desktop/NYU_RoboMaster_Cpp_ws$ colcon build --symlink-install 
Starting >>> camera_architecture
Starting >>> demo_cv
Finished <<< camera_architecture [0.22s]                                                           
Finished <<< demo_cv [5.88s]                     

Summary: 2 packages finished [6.34s]
nyu_robomaster@gaurang-legion:~/Desktop/NYU_RoboMaster_Cpp_ws$ source install/setup.sh
nyu_robomaster@gaurang-legion:~/Desktop/NYU_RoboMaster_Cpp_ws$ ros2 run demo_cv video_publisher 
[INFO] [1697220900.586999303] [video_publisher]: GPU is not available.

```
