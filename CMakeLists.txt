cmake_minimum_required(VERSION 3.24)

project(PDF2PIC LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(pdf2pic
    src/main.cpp
)

target_link_libraries(pdf2pic PRIVATE

)

target_include_directories(pdf2pic PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)
