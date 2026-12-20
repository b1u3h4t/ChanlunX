cmake_minimum_required(VERSION 3.20)
project(ChanlunX VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Windows 10 1909 (build 18363) is the minimum runtime target.
if (WIN32)
    add_compile_definitions(WINVER=0x0A00 _WIN32_WINNT=0x0A00)
endif()

option(CHANLUNX_BUILD_TESTS "Build GoogleTest unit tests" ON)
if (CMAKE_CROSSCOMPILING)
    set(CHANLUNX_BUILD_TESTS OFF CACHE BOOL "Build GoogleTest unit tests" FORCE)
endif()

function(chanlunx_msvc_runtime target runtime)
    if (MSVC AND TARGET ${target})
        set_property(TARGET ${target} PROPERTY MSVC_RUNTIME_LIBRARY "${runtime}")
        target_compile_options(${target} PRIVATE /utf-8)
    endif()
endfunction()

# ============================================================
# 1. 核心算法静态库：chanlunx_core (插件自包含 /MT)
# ============================================================
set(CORE_SRCS
    Bi.cpp
    Duan.cpp
    ZhongShu.cpp
    KxianChuLi.cpp
    BiChuLi.cpp
)
add_library(chanlunx_core STATIC ${CORE_SRCS})
target_include_directories(chanlunx_core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
chanlunx_msvc_runtime(chanlunx_core "MultiThreaded$<$<CONFIG:Debug>:Debug>")

# ============================================================
# 2. 插件 DLL：ChanlunX (依赖 chanlunx_core，/MT 静态 CRT)
# ============================================================
if (WIN32)
    set(DLL_SRCS Main.cpp ChanlunX.def)
    add_library(ChanlunX SHARED ${DLL_SRCS})
    target_link_libraries(ChanlunX PRIVATE chanlunx_core)
    set_target_properties(ChanlunX PROPERTIES
        PREFIX ""
        OUTPUT_NAME "ChanlunX"
    )
    chanlunx_msvc_runtime(ChanlunX "MultiThreaded$<$<CONFIG:Debug>:Debug>")
    if (MSVC)
        target_link_options(ChanlunX PRIVATE
            /SUBSYSTEM:WINDOWS,10.0
            /DYNAMICBASE
            /NXCOMPAT
        )
    endif()
endif()

# ============================================================
# 3. GoogleTest 测试框架 (FetchContent，无外部依赖)
# ============================================================
if (CHANLUNX_BUILD_TESTS)
    set(gtest_force_shared_crt ON CACHE BOOL "Use shared CRT for GoogleTest" FORCE)
    set(INSTALL_GTEST OFF CACHE BOOL "Disable GoogleTest install" FORCE)

    include(FetchContent)
    FetchContent_Declare(
        googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG v1.14.0
    )
    FetchContent_MakeAvailable(googletest)

    enable_testing()
    # chanlunx_test 不链接 chanlunx_core，而是直接编译算法源文件
    # Debug 用 /MDd，Release 用 /MD，并与 GoogleTest 保持同一套 CRT
    add_executable(chanlunx_test tests/chanlunx_test.cpp ${CORE_SRCS})
    target_link_libraries(chanlunx_test PRIVATE GTest::gtest_main)
    chanlunx_msvc_runtime(chanlunx_test "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL")
    foreach(gtest_target gtest gtest_main gmock gmock_main)
        chanlunx_msvc_runtime(${gtest_target} "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL")
    endforeach()

    include(GoogleTest)
    gtest_discover_tests(chanlunx_test)
endif()

if (MINGW AND TARGET ChanlunX)
    target_link_options(ChanlunX PRIVATE
        -static
        -static-libgcc
        -static-libstdc++
        -Wl,--subsystem,windows:10.0
        -Wl,--major-os-version,10
        -Wl,--minor-os-version,0
        -Wl,--major-subsystem-version,10
        -Wl,--minor-subsystem-version,0
    )
endif()
