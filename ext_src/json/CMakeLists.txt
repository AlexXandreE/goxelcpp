
# assuming commit: 9cf18e37
# https://github.com/json-parser/json-parser/tree/9cf18e37d4ec7b99991df06f73e47a8077b350eb
# Next one changed .h and we dont have those changes

project(json LANGUAGES C)

add_library(json-parser STATIC json.c)

# assuming commit: e159ecd
# https://github.com/json-parser/json-builder/commit/e159ecd340983c2ff9165a465c9477b08ba8a465
add_library(json-builder STATIC json-builder.c)

target_include_directories(json-parser PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(json-builder PUBLIC json-parser)
