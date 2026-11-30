cmake_minimum_required(VERSION 3.10)

project(skalog)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Can be replaced by PROJECT_IS_TOP_LEVEL for CMake >= 3.21
if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
	set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
	set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
	set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
endif()

option(SKALOG_NO_TEST "Disable building tests" OFF)
option(BUILD_WITH_BENCHS "Enable building benchmarks" OFF)
option(SKALOG_NO_RLUTIL "Disable rlutil support" OFF)

add_subdirectory(src)

if(NOT SKALOG_NO_TEST)
	add_subdirectory(test)
endif()

if(BUILD_WITH_BENCHS)
	add_subdirectory(bench)
endif()
