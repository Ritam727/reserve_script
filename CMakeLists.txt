
cmake_minimum_required(VERSION 3.25)

project(compiler
  VERSION 0.1.0
  DESCRIPTION "A compiler written in C++"
  LANGUAGES CXX
)

# C++ standard
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Project options
option(COMPILER_BUILD_TESTS "Build tests" ON)

# Shared project-wide compiler settings
# include(cmake/CompilerOptions.cmake)

# Subprojects
# add_subdirectory(modules/lexer)
# add_subdirectory(modules/parser)

# Applications
# add_subdirectory(apps/compiler)
add_executable(compiler main.cpp)

# Tests
if(COMPILER_BUILD_TESTS)
  # enable_testing()
  # add_subdirectory(tests)
endif()
