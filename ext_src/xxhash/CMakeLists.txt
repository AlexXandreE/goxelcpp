
add_library(xxhash STATIC xxhash.c)

target_include_directories(xxhash PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")

target_compile_definitions(xxhash PRIVATE XXH_NO_LONG_LONG)
