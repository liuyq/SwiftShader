<<<<<<< HEAD   (fdb6700ecb04103b658d2e4623d6bc663ba80ea8 Regres: Update test lists @ 681d07e7)
||||||| BASE   (cc60dc9f7e37fd3be68087679dbce672b2809e48 Squashed 'third_party/SPIRV-Headers/' changes from 268a06176)
cmake_minimum_required(VERSION 3.14)

project(TEST_PKGCONFIG LANGUAGES CXX)

add_library(pkgconfig_example STATIC)

target_sources(pkgconfig_example PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/../example.cpp
)

find_package(PkgConfig REQUIRED)

pkg_check_modules(SPIRV_HEADERS REQUIRED IMPORTED_TARGET SPIRV-Headers)

target_link_libraries(pkgconfig_example PRIVATE
    PkgConfig::SPIRV_HEADERS
)

if (NOT DEFINED SPIRV_HEADERS_VERSION)
    message(FATAL_ERROR "SPIRV_HEADERS_VERSION not defined!")
endif()

message(STATUS "PkgConfig::SPIRV_HEADERS version = ${SPIRV_HEADERS_VERSION}")
=======
# Copyright (c) 2015-2024 The Khronos Group Inc.
# SPDX-License-Identifier: MIT

cmake_minimum_required(VERSION 3.14)

project(TEST_PKGCONFIG LANGUAGES CXX)

add_library(pkgconfig_example STATIC)

target_sources(pkgconfig_example PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/../example.cpp
)

find_package(PkgConfig REQUIRED)

pkg_check_modules(SPIRV_HEADERS REQUIRED IMPORTED_TARGET SPIRV-Headers)

target_link_libraries(pkgconfig_example PRIVATE
    PkgConfig::SPIRV_HEADERS
)

if (NOT DEFINED SPIRV_HEADERS_VERSION)
    message(FATAL_ERROR "SPIRV_HEADERS_VERSION not defined!")
endif()

message(STATUS "PkgConfig::SPIRV_HEADERS version = ${SPIRV_HEADERS_VERSION}")
>>>>>>> BRANCH (054c835fd88b3427a5ee7413769b933149d82e9f Squashed 'third_party/SPIRV-Headers/' changes from 5e3ad389e)
