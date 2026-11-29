file(GLOB_RECURSE SOURCES
    src/*.h
    src/*.cpp
)

string(REGEX REPLACE "CMakeFiles/[^;]+;?" "" SOURCES "${SOURCES}")

add_library(skalog ${SOURCES})
set_target_properties(skalog
    PROPERTIES
        POSITION_INDEPENDENT_CODE ON
)
target_compile_features(
    skalog
    PUBLIC
        # Make it public so every consumer inherits at least C++17
        cxx_std_17
)
target_include_directories(
    skalog
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
        $<INSTALL_INTERFACE:include>
)
if(NOT SKALOG_NO_RLUTIL)
    target_include_directories(
        skalog
        PRIVATE
            # rlutil is only used in a .cpp file, so it doesn't need to be public
            $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/external/rlutil>
    )
else()
    target_compile_definitions(skalog PRIVATE SKALOG_NO_RLUTIL)
endif()
