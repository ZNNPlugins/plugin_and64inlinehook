cmake_minimum_required(VERSION 3.22.1)
set(BUILD_SHARED_LIBS OFF)

if (ANDROID_ABI STREQUAL "arm64-v8a")
    add_library(and64inlinehook STATIC
        ${CMAKE_CURRENT_SOURCE_DIR}/and64inlinehook_wrap.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/and64inlinehook/And64InlineHook.hpp
    )
    target_include_directories(and64inlinehook
        PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/and64inlinehook
    )
    target_compile_options(and64inlinehook PRIVATE -w)
endif()

