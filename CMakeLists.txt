cmake_minimum_required(VERSION 3.25)
project(course2_lab3 VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(course2_lab3 main.cpp)
target_compile_features(course2_lab3 PRIVATE cxx_std_20)
set_target_properties(course2_lab3 PROPERTIES CXX_EXTENSIONS OFF)

if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(course2_lab3 PRIVATE -Wall -Wextra -Wpedantic)
endif()

if(MINGW)
    target_link_options(course2_lab3 PRIVATE -static)
endif()

find_package(Boost CONFIG REQUIRED)
add_executable(tests tests.cpp)
target_link_libraries(tests PRIVATE Boost::headers)
target_compile_features(tests PRIVATE cxx_std_20)
set_target_properties(tests PROPERTIES CXX_EXTENSIONS OFF)
if(MINGW)
    target_link_options(tests PRIVATE -static)
endif()

enable_testing()
add_test(NAME tests COMMAND tests)
