# Copyright (c) Meta Platforms, Inc. and affiliates.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

cmake_minimum_required(VERSION 3.14)

project("fb303" LANGUAGES CXX C)
if (NOT DEFINED PACKAGE_VERSION)
  set(PACKAGE_VERSION "1.0.0")
endif()

if (NOT DEFINED CPACK_GENERATOR)
  set(CPACK_GENERATOR "RPM")
endif()
include(CPack)

option(PYTHON_EXTENSIONS
  "Build Python bindings for fb303"
  ON
)
option(FB303_THRIFT_PYTHON
  "Generate and install thrift-python modules for fb303_core.thrift"
  OFF
)
# A parent project's BUILD_TESTS is for its own tests. Set before option(),
# which then adds no BUILD_TESTS to the parent's cache.
if (NOT CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
  set(BUILD_TESTS OFF)
endif()
option(BUILD_TESTS "Build fb303's tests and register them with CTest" OFF)

if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 20)
  set(CMAKE_CXX_STANDARD_REQUIRED ON)
  message(STATUS "setting C++ standard to C++${CMAKE_CXX_STANDARD}")
endif()
set(CMAKE_CXX_EXTENSIONS OFF)

# Explicitly enable coroutine support, since GCC does not enable it
# by default when targeting C++17.
if (CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
  add_compile_options($<$<COMPILE_LANGUAGE:CXX>:-fcoroutines>)
endif()

set(INCLUDE_INSTALL_DIR include CACHE STRING
    "The subdirectory where header files should be installed")
set(LIB_INSTALL_DIR lib CACHE STRING
    "The subdirectory where libraries should be installed")
set(CMAKE_INSTALL_DIR lib/cmake/fb303 CACHE STRING
    "The subdirectory where CMake package config files should be installed")

# CMake include directories
set(CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/CMake"
  "${CMAKE_CURRENT_SOURCE_DIR}/build/fbcode_builder/CMake"
  ${CMAKE_MODULE_PATH})

find_package(Gflags REQUIRED)

find_package(Glog MODULE REQUIRED)

# If folly is being built from source (FetchContent), skip find_package
if (NOT DEFINED folly_SOURCE_DIR)
  find_package(folly CONFIG REQUIRED)
endif()

set(THREADS_PREFER_PTHREAD_FLAG ON)
find_package(Threads REQUIRED)

find_package(fmt CONFIG REQUIRED)
# If fbthrift/fizz/wangle are being built from source (FetchContent), skip
# find_package
if (NOT DEFINED fbthrift_SOURCE_DIR)
  find_package(thrift CONFIG REQUIRED)
  if (PYTHON_EXTENSIONS)
    # add_fbthrift_py_library() depends on FBThrift::thrift_py.py_lib.
    find_package(FBThrift CONFIG REQUIRED)
  endif()
endif()
if (NOT DEFINED fizz_SOURCE_DIR)
  find_package(fizz CONFIG REQUIRED)
endif()
if (NOT DEFINED wangle_SOURCE_DIR)
  find_package(wangle CONFIG REQUIRED)
endif()

include(FBThriftPyLibrary)

add_subdirectory(fb303/thrift)

file(GLOB fb303_SOURCES fb303/*.cpp fb303/detail/*.cpp)
file(GLOB fb303_HEADERS fb303/*.h fb303/detail/*.h)

install(
  DIRECTORY fb303
  DESTINATION ${INCLUDE_INSTALL_DIR}
  FILES_MATCHING PATTERN *.h
)

add_library(fb303 ${fb303_SOURCES} ${fb303_HEADERS})
add_library(fb303::fb303 ALIAS fb303)
if (BUILD_SHARED_LIBS)
  set_property(TARGET fb303 PROPERTY VERSION ${PACKAGE_VERSION})
endif ()

# The dependency include directories describe this build, not the installed
# package, so they are confined to the build interface. Unwrapped, they were
# written into the installed fb303-targets.cmake, where a consumer resolves
# them on its own machine: a getdeps build exported the absolute
# installed/glog-<hash>/include it happened to compile against, and on
# CentOS 10, where gflags comes from the EPEL rpm whose cmake config is found
# through the /lib64 -> usr/lib64 symlink, GFLAGS_INCLUDE_DIR is "//include",
# which fails find_package(fb303) outright. Consumers reach both through
# Folly::folly, which lists them in FOLLY_INCLUDE_DIRECTORIES.
target_include_directories(fb303 PUBLIC
  $<BUILD_INTERFACE:${GFLAGS_INCLUDE_DIR}>
  $<BUILD_INTERFACE:${GLOG_INCLUDE_DIR}>
  $<BUILD_INTERFACE:${DOUBLE_CONVERSION_INCLUDE_DIR}>
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
  $<INSTALL_INTERFACE:${INCLUDE_INSTALL_DIR}>
)

target_link_libraries(fb303
  fb303_thrift_cpp
  Folly::folly
  thrift::rpc
)

install(
  TARGETS fb303
  EXPORT fb303-exports
  LIBRARY DESTINATION "${LIB_INSTALL_DIR}"
  ARCHIVE DESTINATION "${LIB_INSTALL_DIR}"
)

# Install CMake package configuration files for fb303
include(CMakePackageConfigHelpers)
configure_package_config_file(
  CMake/fb303-config.cmake.in
  fb303-config.cmake
  INSTALL_DESTINATION ${CMAKE_INSTALL_DIR}
  PATH_VARS
    INCLUDE_INSTALL_DIR
    CMAKE_INSTALL_DIR
)
install(
  FILES ${CMAKE_CURRENT_BINARY_DIR}/fb303-config.cmake
  DESTINATION ${CMAKE_INSTALL_DIR}
)
install(
  EXPORT fb303-exports
  FILE fb303-targets.cmake
  NAMESPACE fb303::
  DESTINATION ${CMAKE_INSTALL_DIR}
)

if (BUILD_TESTS)
  enable_testing()
  find_package(GTest CONFIG REQUIRED)
  # One executable, and one CTest test, per source file in fb303/test.
  foreach(test_name LegacyClockTest TimeseriesTest TimeseriesHistogramTest)
    add_executable(${test_name} fb303/test/${test_name}.cpp)
    target_link_libraries(${test_name} fb303 GTest::gtest_main)
    add_test(NAME ${test_name} COMMAND ${test_name})
  endforeach()
endif()
