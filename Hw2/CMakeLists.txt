cmake_minimum_required(VERSION 3.10)
project(Rasterizer2)

SET(EXECUTABLE_OUTPUT_PATH "${PROJECT_SOURCE_DIR}/build")
SET(LIBRARY_OUTPUT_PATH "${PROJECT_SOURCE_DIR}/build")

include_directories("I:/clion/Games/101/eigen-5.0.0/")

set(CMAKE_PREFIX_PATH "I:/clion/Games/101/opencv-4.12.0")
find_package(OpenCV REQUIRED)
include_directories(${OpenCV_INCLUDE_DIRS})

set(CMAKE_CXX_STANDARD 17)

include_directories(/usr/local/include)

add_executable(${PROJECT_NAME} main.cpp rasterizer.hpp rasterizer.cpp global.hpp Triangle.hpp Triangle.cpp)
target_link_libraries(${PROJECT_NAME} ${OpenCV_LIBRARIES})

file(GLOB OPENCV_DLLS "I:/clion/Games/101/opencv-4.12.0/x64/mingw/bin/*.dll")

file(
    COPY ${OPENCV_DLLS}
    DESTINATION ${EXECUTABLE_OUTPUT_PATH}
)
