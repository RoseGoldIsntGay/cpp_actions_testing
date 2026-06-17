cmake_minimum_required(VERSION 3.14)
project(cpp_actions_testing CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(calculator_lib src/calculator.cpp)

enable_testing()

include(FetchContent)
FetchContent_Declare(
        googletest
        URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip
)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

add_executable(run_tests test/test.cpp)

target_link_libraries(run_tests PRIVATE calculator_lib GTest::gtest_main)

include(GoogleTest)
gtest_discover_tests(run_tests)