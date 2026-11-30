file(GLOB_RECURSE SOURCES
	src/*.h
	src/*.cpp
)

string(REGEX REPLACE "[^;]*CMakeFiles/[^;]+;?" "" SOURCES "${SOURCES}")

add_executable(skalog_test ${SOURCES})
find_package(Threads REQUIRED)
target_link_libraries(skalog_test skalog Threads::Threads)
target_include_directories(
	skalog_test
	PRIVATE
		${PROJECT_SOURCE_DIR}/external/doctest
)
