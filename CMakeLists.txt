cmake_minimum_required(VERSION 3.7)
project(Filters)

include(filters.cmake)

# The GPAC files compiled here define more than the filter uses: hidden (local.h),
# what nothing calls leaves the module.
add_definitions(-fpic -fvisibility=hidden)
add_compile_options(-include ${CMAKE_CURRENT_SOURCE_DIR}/local.h)

# libogg is linked below: without this, gpac/internal/ogg.h renames its functions
# to gf_ogg_*, which are GPAC's own copy of the library.
add_definitions(-DGPAC_EXTERNAL_LIBOGG)

SET(ogg_SRC
        ${CMAKE_CURRENT_SOURCE_DIR}/dmx_ogg.c
        ${CMAKE_CURRENT_SOURCE_DIR}/av_parsers.c
)

SET(ogg_INCLUDE
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

SET(ogg_LIB
        ${CMAKE_CURRENT_SOURCE_DIR}/lib/libogg.a
)

add_filter(ogg
        "${ogg_SRC}"
        "${ogg_LIB}"
        []
        ""
        "${ogg_INCLUDE}"
        ""
        "1")
