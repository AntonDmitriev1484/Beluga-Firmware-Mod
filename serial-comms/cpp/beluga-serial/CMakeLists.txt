cmake_minimum_required(VERSION 3.22)
add_library(beluga-serial)

include( FetchContent )
# Pinned: newer releases of these libraries do not compile with GCC 11.
# daw_header_libraries must be declared first, otherwise daw_json_link fetches
# the latest master.
FetchContent_Declare(
        daw_header_libraries
        GIT_REPOSITORY https://github.com/beached/header_libraries.git
        GIT_TAG 7aba5036a932033b9e8b40018d4e8d2e234a7c3f
)
FetchContent_Declare(
        daw_json_link
        GIT_REPOSITORY https://github.com/beached/daw_json_link
        GIT_TAG 2f2a95150298bf849fbbd07b9649a5b62f532386
)
FetchContent_MakeAvailable(daw_json_link)

add_subdirectory(${CMAKE_CURRENT_LIST_DIR}/serial)

file(GLOB BELUGA_SRC PRIVATE ${CMAKE_CURRENT_LIST_DIR}/src/*.cpp)

target_sources(beluga-serial PRIVATE ${BELUGA_SRC})
target_include_directories(beluga-serial PUBLIC ${CMAKE_CURRENT_LIST_DIR}/include)
target_link_libraries(beluga-serial PUBLIC daw::daw-json-link pthread serial)
