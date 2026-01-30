cmake_minimum_required(VERSION 3.10)
project(Homework)

set(CMAKE_CXX_STANDARD 17)

include_directories("I:/clion/Games/101/eigen-5.0.0/")

set(CMAKE_PREFIX_PATH "I:/clion/Games/101/opencv-4.12.0")
find_package(OpenCV REQUIRED)
include_directories(${OpenCV_INCLUDE_DIRS})

add_subdirectory(Hw1)
add_subdirectory(Hw2)