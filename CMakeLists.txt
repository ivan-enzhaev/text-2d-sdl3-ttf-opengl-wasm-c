set(CMAKE_BUILD_TYPE "Debug")

cmake_minimum_required(VERSION 3.21)
project(text-2d-sdl3-ttf-opengl-wasm-c)

# Set the C standard
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)

set(SDL3_DIR "C:/libs/SDL3-devel-3.4.10-wasm/lib/cmake/SDL3")
set(SDL3_ttf_DIR "C:/libs/SDL3_ttf-devel-3.2.2-wasm/lib/cmake/SDL3_ttf")

set(FREETYPE_INCLUDE_DIRS "C:/libs/freetype-2.14.3-wasm/include")
set(FREETYPE_LIBRARY "C:/libs/freetype-2.14.3-wasm/lib/libfreetype.a")

find_package(SDL3 REQUIRED)
find_package(SDL3_ttf REQUIRED)

add_executable(app)

target_include_directories(app PRIVATE C:/libs/cglm-0.9.6/include)

# Add source code to the project
target_sources(app
    PRIVATE
    src/main.c
)

# Emscripten Linker Options for WebGL 2.0 / OpenGL ES 3.0
target_link_options(app PRIVATE 
    "-sUSE_SDL=0"
    "-sMAX_WEBGL_VERSION=2"
    "-sMIN_WEBGL_VERSION=2"
    "-sFULL_ES3=1"
    "SHELL:--embed-file ${CMAKE_CURRENT_SOURCE_DIR}/assets/fonts/LiberationSans-Regular.ttf@/assets/fonts/LiberationSans-Regular.ttf"
)

target_link_libraries(app PRIVATE SDL3_ttf::SDL3_ttf SDL3::SDL3)
