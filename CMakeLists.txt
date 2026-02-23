cmake_minimum_required(VERSION 3.31)
project(AsynAsio)

include(FetchContent)

FetchContent_Declare(
        asio
        GIT_REPOSITORY https://github.com/boostorg/asio
        GIT_TAG boost-1.90.0
)

set(CMAKE_CXX_STANDARD 20)

add_executable(AsynAsio
        echo/main.cpp
)

FetchContent_MakeAvailable(asio)
target_link_libraries(AsynAsio PUBLIC asio)
