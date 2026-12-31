cmake_minimum_required(VERSION 3.20)

project(GoxelCpp LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(WIN32)
elseif(APPLE)
elseif(UNIX)
endif()

file(GLOB_RECURSE SOURCES "${CMAKE_CURRENT_LIST_DIR}/src/*.cpp" 
                          "${CMAKE_CURRENT_LIST_DIR}/src/*.c"
                          #"${CMAKE_CURRENT_LIST_DIR}/ext_src/xxhash/*.c"
                          #"${CMAKE_CURRENT_LIST_DIR}/ext_src/yocto/*.cpp"
)

include_directories(${PROJECT_SOURCE_DIR}/src)
include_directories(${PROJECT_SOURCE_DIR}/ext_src/uthash)
include_directories(${PROJECT_SOURCE_DIR}/ext_src/nfd)
include_directories(${PROJECT_SOURCE_DIR}/ext_src/stb)
include_directories(${PROJECT_SOURCE_DIR}/ext_src/xxhash)
include_directories(${PROJECT_SOURCE_DIR}/ext_src/yocto)
include_directories(${PROJECT_SOURCE_DIR}/ext_src/meshoptimizer)


add_executable(${PROJECT_NAME} 
    ${SOURCES}
    ext_src/nfd/nfd_gtk.cpp # TODO remove this to be cross platform
)

if(APPLE)
    # TODO
elseif(UNIX)
    find_package(OpenGL REQUIRED)
    find_package(Threads REQUIRED)
    find_package(PkgConfig REQUIRED)

    pkg_check_modules(GLFW REQUIRED IMPORTED_TARGET glfw3)
    pkg_check_modules(GTK REQUIRED IMPORTED_TARGET gtk+-3.0)
    
    target_link_libraries(${PROJECT_NAME} PRIVATE
        OpenGL::GL
        Threads::Threads
        PkgConfig::GLFW
        PkgConfig::GTK
        dl
        m
    )
elseif(WIN32)
    # TODO
endif()

target_compile_options(${PROJECT_NAME} PRIVATE
    -include "${PROJECT_SOURCE_DIR}/src/config.h"
)
