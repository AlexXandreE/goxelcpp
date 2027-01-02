
project(quickjs LANGUAGES C)

add_library(${PROJECT_NAME} STATIC
    quickjs.c
    quickjs-libc.c
    libregexp.c
    libunicode.c
    cutils.c
)

# Same as it is in Goxel atm
set_target_properties(${PROJECT_NAME} PROPERTIES
    C_STANDARD 99
    C_EXTENSIONS YES
)

target_compile_definitions(${PROJECT_NAME} PRIVATE
    _GNU_SOURCE
    CONFIG_VERSION=\"2021-03-27\" # use same config for now
)

target_include_directories(${PROJECT_NAME} PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}"
)

find_package(Threads REQUIRED)
target_link_libraries(quickjs PRIVATE
    Threads::Threads
    dl
    m
)
