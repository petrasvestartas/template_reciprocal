# template_reciprocal: Reciprocal frames by rotation and by move, a template of wood (https://github.com/petrasvestartas/wood).
#
# Built two ways:
#   - inside wood, as the submodule wood/templates/reciprocal: wood is configured already and builds this
#     template's examples and tests with its own (WOOD_TEMPLATE_TARGETS);
#   - on its own, `cmake -S . -B build`: wood from WOOD_LOCAL, else ../wood beside this repository, else a
#     clone of wood main (without its template submodules); only wood_core is built from it.
cmake_minimum_required(VERSION 3.27)
project(template_reciprocal CXX)

# ═══════════════════════════════════════════════════════════════════════════
# wood
# ═══════════════════════════════════════════════════════════════════════════
if(NOT TARGET wood_core)
    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED True)
    set(CMAKE_BUILD_TYPE Release)
    set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
    if(MSVC)
        add_compile_options(/utf-8)
    endif()
    set(WOOD_LOCAL "$ENV{WOOD_LOCAL}" CACHE PATH "Local wood checkout; ../wood beside this repository, or a clone of wood main when empty")
    if(NOT WOOD_LOCAL AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../wood/CMakeLists.txt")
        set(WOOD_LOCAL "${CMAKE_CURRENT_SOURCE_DIR}/../wood")
    endif()
    include(FetchContent)
    if(WOOD_LOCAL)
        message(STATUS "template_reciprocal: using local wood at ${WOOD_LOCAL}")
        add_subdirectory(${WOOD_LOCAL} ${CMAKE_BINARY_DIR}/wood)
    else()
        FetchContent_Declare(wood
            GIT_REPOSITORY https://github.com/petrasvestartas/wood.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
            GIT_SUBMODULES ""
        )
        FetchContent_MakeAvailable(wood)
    endif()
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Templates this one builds on
# ═══════════════════════════════════════════════════════════════════════════
# Inside wood they are added before this one; alone, each comes from ../template_<name> beside this repository or a
# clone of its main, and brings the templates it needs itself.
include(FetchContent)
foreach(template IN ITEMS chevron)
    if(TARGET template_${template})
        continue()
    endif()
    if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../template_${template}/CMakeLists.txt")
        add_subdirectory("${CMAKE_CURRENT_SOURCE_DIR}/../template_${template}" "${CMAKE_BINARY_DIR}/template_${template}")
    else()
        FetchContent_Declare(template_${template}
            GIT_REPOSITORY https://github.com/petrasvestartas/template_${template}.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
        )
        FetchContent_MakeAvailable(template_${template})
    endif()
endforeach()

# ═══════════════════════════════════════════════════════════════════════════
# The template
# ═══════════════════════════════════════════════════════════════════════════
# Headers are included from this repository's root, as `src/templates/reciprocal/...`, the same path as inside wood.
add_library(template_reciprocal STATIC
    src/templates/reciprocal/reciprocal_boundary.cpp
    src/templates/reciprocal/reciprocal_guide.cpp
    src/templates/reciprocal/reciprocal_move.cpp
    src/templates/reciprocal/reciprocal_rotation.cpp
    src/templates/reciprocal/reciprocal_surface.cpp
)
target_include_directories(template_reciprocal PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(template_reciprocal PUBLIC $<COMPILE_ONLY:wood_core> template_chevron)
if(NOT MSVC)
    target_compile_options(template_reciprocal PRIVATE -Wall -Wextra -Wpedantic)
endif()
target_precompile_headers(template_reciprocal REUSE_FROM wood_core)

# examples, tests and tools: when this repository is the project, or wood builds its templates' targets
if(NOT PROJECT_IS_TOP_LEVEL AND NOT WOOD_TEMPLATE_TARGETS)
    return()
endif()
if(PROJECT_IS_TOP_LEVEL)
    enable_testing()
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Examples
# ═══════════════════════════════════════════════════════════════════════════
set(TEMPLATE_RECIPROCAL_EXAMPLES
    templates_reciprocal_1_rotation
    templates_reciprocal_2_move
)
foreach(example IN LISTS TEMPLATE_RECIPROCAL_EXAMPLES)
    ADD_EXE(${example} examples/${example}.cpp)
    target_link_libraries(${example} PRIVATE template_reciprocal)
endforeach()
