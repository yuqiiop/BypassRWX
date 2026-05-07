cmake_minimum_required(VERSION 4.2)
project(BypassRWX C)

set(CMAKE_C_STANDARD 11)
add_compile_options("/utf-8")
set(EXECUTABLE_OUTPUT_PATH ${CMAKE_SOURCE_DIR}/bin)

add_executable(BypassRWX main.c ntdll.h)

target_link_libraries(BypassRWX PRIVATE
        ntdll
        kernel32
        user32
        gdi32
        winspool
        comdlg32
        advapi32
        shell32
        ole32
        oleaut32
        uuid
        odbc32
        odbccp32
)