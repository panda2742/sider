cmake_minimum_required(VERSION 3.10)
project(sider LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Werror -MD -Wshadow -g3 -std=c++11")

if (${CMAKE_SYSTEM_NAME} MATCHES "Darwin")
	add_compile_options($<$<COMPILE_LANGUAGE:CXX>:-fexperimental-library>)
endif()

include_directories(include)

set(SOURCES
	src/main.cpp
)

add_executable(sider ${SOURCES})

target_include_directories(sider PUBLIC
	${CMAKE_SOURCE_DIR}/include
)