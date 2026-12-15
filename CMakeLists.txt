cmake_minimum_required(VERSION 3.12)

project(offsetAllocator LANGUAGES CXX)

set(SOURCE_FILES
   offsetAllocator.cpp
   offsetAllocator.hpp
)

add_library(${PROJECT_NAME} ${SOURCE_FILES})
target_compile_features(${PROJECT_NAME} PRIVATE cxx_std_20)

if(COMMAND setup_target_libs)
   setup_target_libs(${PROJECT_NAME})
endif()

option(OFFSET_ALLOCATOR_BUILD_TESTS "Build OffsetAllocator tests (requires Catch2 3)" OFF)
if(OFFSET_ALLOCATOR_BUILD_TESTS)
   enable_testing()
   find_package(Catch2 3 REQUIRED)
   add_executable(offsetAllocatorTests offsetAllocatorTests.cpp)
   target_compile_features(offsetAllocatorTests PRIVATE cxx_std_20)
   target_link_libraries(offsetAllocatorTests PRIVATE ${PROJECT_NAME} Catch2::Catch2WithMain)
   add_test(NAME offsetAllocatorTests COMMAND offsetAllocatorTests)
endif()
