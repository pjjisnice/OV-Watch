cmake_minimum_required(VERSION 3.10)
project(lvgl)
set(CMAKE_C_STANDARD 11) # C11
set(CMAKE_CXX_STANDARD 17) # C17
set(CMAKE_CXX_STANDARD_REQUIRED ON)

INCLUDE_DIRECTORIES(${PROJECT_SOURCE_DIR})

file(GLOB_RECURSE INCLUDES "lv_drivers/*.h" "lv_demos/*.h" "lvgl/*.h" "user_test/*.h" "user_test/GUI_App/Screens/Inc/*.h" "user_test/Func/Inc/*.h" "./*.h")
file(GLOB_RECURSE SOURCES "lv_drivers/*.c" "lv_demos/*.c" "lvgl/*.c" "user_test/*.c" "user_test/GUI_App/Screens/Src/*.c" "user_test/Func/Src/*.c")

SET(EXECUTABLE_OUTPUT_PATH ${PROJECT_SOURCE_DIR}/bin)
SET(CMAKE_CXX_FLAGS "-O3")

# 指定本机 SDL2 路径
list(APPEND CMAKE_PREFIX_PATH "C:/SDL2/SDL2-2.32.10/x86_64-w64-mingw32")
find_package(SDL2 REQUIRED)
include_directories(${SDL2_INCLUDE_DIRS} "C:/SDL2/SDL2-2.32.10/x86_64-w64-mingw32/include")
link_directories("C:/SDL2/SDL2-2.32.10/x86_64-w64-mingw32/lib")

add_executable(main main.c mouse_cursor_icon.c ${SOURCES} ${INCLUDES})

# 自动拷贝 SDL2.dll 到 bin 目录下
file(COPY "C:/SDL2/SDL2-2.32.10/x86_64-w64-mingw32/bin/SDL2.dll" DESTINATION ${EXECUTABLE_OUTPUT_PATH})

add_compile_definitions(LV_CONF_INCLUDE_SIMPLE)
target_link_libraries(main PRIVATE SDL2)
add_custom_target(run COMMAND ${EXECUTABLE_OUTPUT_PATH}/main)