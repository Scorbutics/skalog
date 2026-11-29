

file(GLOB_RECURSE SOURCES
	src/*.h
	src/*.cpp
)

string(REGEX REPLACE "[^;]*CMakeFiles/[^;]+;?" "" SOURCES "${SOURCES}")

add_executable(skalog_bench ${SOURCES})
find_package(Threads REQUIRED)

set(LIBS skalog benchmark)
IF(WIN32)
    set(LIBS ${LIBS} shlwapi)
ENDIF(WIN32)

target_link_libraries(skalog_bench ${LIBS} Threads::Threads)
target_include_directories(
	skalog_bench
	PRIVATE
		${CMAKE_CURRENT_SOURCE_DIR}/external/benchmark/include
)
target_link_directories(
	skalog_bench
	PRIVATE
		# I'm not sure about these, but just in case I kept them
		${CMAKE_CURRENT_SOURCE_DIR}/external/build/src
		${CMAKE_CURRENT_SOURCE_DIR}/external/build/lib
)

