cmake_minimum_required(VERSION 3.22)

project(GoxelCpp LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

file(GLOB_RECURSE SOURCES "${CMAKE_CURRENT_LIST_DIR}/src/*.cpp" 
                          "${CMAKE_CURRENT_LIST_DIR}/src/*.c"
)

add_subdirectory(ext_src/xxhash)
add_subdirectory(ext_src/meshoptimizer)
add_subdirectory(ext_src/quickjs)
add_subdirectory(ext_src/json)
add_subdirectory(ext_src/inih)
add_subdirectory(ext_src/imgui)
add_subdirectory(ext_src/imguizmo)

set(YOCTO_APPS OFF CACHE BOOL "" FORCE)
set(YOCTO_OPENGL OFF CACHE BOOL "" FORCE)

add_subdirectory(ext_src/yocto-gl)

# They were going to bin/ as defined in its cmake
foreach(target yocto stb_image tinyexr cgltf)
    set_target_properties(${target} PROPERTIES
        ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/ext_src/yocto-gl"
    )
endforeach()

if(WIN32)
    set(NFD_BACKEND "ext_src/nfd/nfd_win.cpp")
elseif(APPLE)
    set(NFD_BACKEND "ext_src/nfd/nfd_cocoa.m")
elseif(UNIX)
    set(NFD_BACKEND "ext_src/nfd/nfd_gtk.cpp")
endif()

add_executable(${PROJECT_NAME} 
    ${SOURCES}
    ${NFD_BACKEND}
)

target_include_directories(${PROJECT_NAME} PRIVATE ${PROJECT_SOURCE_DIR}/src)
target_include_directories(${PROJECT_NAME} PRIVATE ${PROJECT_SOURCE_DIR}/ext_src/uthash)
target_include_directories(${PROJECT_NAME} PRIVATE ${PROJECT_SOURCE_DIR}/ext_src/nfd)
target_include_directories(${PROJECT_NAME} PRIVATE ${PROJECT_SOURCE_DIR}/ext_src/stb)

target_compile_options(${PROJECT_NAME} PRIVATE
    -include "${PROJECT_SOURCE_DIR}/src/config.h"
)

target_link_libraries(${PROJECT_NAME} PRIVATE 
    meshoptimizer 
    xxhash 
    yocto
    quickjs
    json-parser
    json-builder
    inih
    imgui
    imguizmo
)

if(APPLE)
    enable_language(OBJC)

    target_compile_options(${PROJECT_NAME} PRIVATE
        -Wno-deprecated-declarations
    )
    
    target_compile_definitions(${PROJECT_NAME} PRIVATE
        GLFW_EXPOSE_NATIVE_COCOA
    )

    set_target_properties(${PROJECT_NAME} PROPERTIES
        MACOSX_BUNDLE TRUE
        MACOSX_BUNDLE_BUNDLE_NAME "GoxelCpp"
        MACOSX_BUNDLE_GUI_IDENTIFIER "com.goxelcpp.app"
    )

    find_library(COCOA_LIBRARY Cocoa REQUIRED)
    find_library(IOKIT_LIBRARY IOKit REQUIRED)
    find_library(APPKIT AppKit REQUIRED)
    find_library(OPENGL_LIBRARY OpenGL REQUIRED)
    find_library(UNIFORMTYPEIDENTIFIERS UniformTypeIdentifiers REQUIRED)

    find_package(PkgConfig REQUIRED)
    pkg_check_modules(GLFW REQUIRED IMPORTED_TARGET glfw3)

    target_link_libraries(${PROJECT_NAME} PRIVATE
        ${COCOA_LIBRARY}
        ${IOKIT_LIBRARY}
        ${APPKIT}
        ${OPENGL_LIBRARY}
        ${UNIFORMTYPEIDENTIFIERS}
        PkgConfig::GLFW
        m
        objc
    )

elseif(UNIX)
    target_compile_options(${PROJECT_NAME} PRIVATE 
        -Wall
        -Werror
    )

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

