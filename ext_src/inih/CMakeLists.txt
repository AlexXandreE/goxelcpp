add_library(inih STATIC ini.c)

target_include_directories(inih PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")

# Keep definition already in the source .h file 
target_compile_definitions(inih PUBLIC INI_HANDLER_LINENO=1)
