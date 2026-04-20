cmake_minimum_required(VERSION 4.0)
project(ExceptionsLab)

set(CMAKE_CXX_STANDARD 20)

add_executable(ExceptionLab main.cpp
        FileUtils.cpp
        FileUtils.h
        GeometryUtils.cpp
        GeometryUtils.h
        Exceptions.cpp
        Exceptions.h)
