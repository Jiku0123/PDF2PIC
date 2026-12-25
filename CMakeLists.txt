cmake_minimum_required(VERSION 3.24)

project(PDF2PIC LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

FetchContent_Declare(
    pdfium
    URL https://github.com/bblanchon/pdfium-binaries/releases/download/chromium/8230/pdfium-win-x64.tgz
    URL_HASH SHA256=87e9e231c61305fb571cd18e2fa19f9d95a2f3604bd2214a82153da9bfaebdfa
)
FetchContent_MakeAvailable(pdfium)

find_package(PDFium REQUIRED
    PATHS "${pdfium_SOURCE_DIR}"
    NO_DEFAULT_PATH
)

add_executable(pdf2pic
    src/main.cpp
)

target_link_libraries(pdf2pic PRIVATE
    pdfium
)

target_include_directories(pdf2pic PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

add_custom_command(TARGET pdf2pic POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        $<TARGET_RUNTIME_DLLS:pdf2pic>
        $<TARGET_FILE_DIR:pdf2pic>
    COMMAND_EXPAND_LISTS
)
