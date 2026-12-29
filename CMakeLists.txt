cmake_minimum_required(VERSION 3.20)

project(7ranj LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS ON)

add_executable(7ranj
    src/main.cpp
)