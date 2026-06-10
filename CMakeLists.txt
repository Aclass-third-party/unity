if(NOT DEFINED UNITY_LIB_MODE)
    set(UNITY_LIB_MODE "${ACLASS_LIB_MODE}")
endif()

if(NOT DEFINED UNITY_EXCLUDE_FLOAT)
    set(UNITY_EXCLUDE_FLOAT ON)
endif()

if(NOT DEFINED UNITY_EXCLUDE_DOUBLE)
    set(UNITY_EXCLUDE_DOUBLE ON)
endif()

if(NOT DEFINED UNITY_EXCLUDE_FLOAT_PRINT)
    set(UNITY_EXCLUDE_FLOAT_PRINT ON)
endif()

if(NOT DEFINED UNITY_SUPPORT_64)
    set(UNITY_SUPPORT_64 OFF)
endif()

if(NOT DEFINED UNITY_EXCLUDE_DETAILS)
    set(UNITY_EXCLUDE_DETAILS OFF)
endif()

set(unity_src unity.c)
set(unity_inc unity.h unity_internals.h)

add_library(unity ${UNITY_LIB_MODE})

target_sources(unity PRIVATE
    ${unity_src}
)

target_sources(unity PUBLIC
    FILE_SET HEADERS
    BASE_DIRS ${CMAKE_CURRENT_SOURCE_DIR}
    FILES     ${unity_inc}
)

if(UNITY_EXCLUDE_FLOAT)
    target_compile_definitions(unity PRIVATE UNITY_EXCLUDE_FLOAT)
endif()

if(UNITY_EXCLUDE_DOUBLE)
    target_compile_definitions(unity PRIVATE UNITY_EXCLUDE_DOUBLE)
endif()

if(UNITY_EXCLUDE_FLOAT_PRINT)
    target_compile_definitions(unity PRIVATE UNITY_EXCLUDE_FLOAT_PRINT)
endif()

if(NOT UNITY_SUPPORT_64)
    target_compile_definitions(unity PRIVATE UNITY_SUPPORT_64=0)
endif()

if(UNITY_EXCLUDE_DETAILS)
    target_compile_definitions(unity PRIVATE UNITY_EXCLUDE_DETAILS)
endif()

install(TARGETS unity
    LIBRARY   DESTINATION lib
    ARCHIVE   DESTINATION lib
    FILE_SET HEADERS DESTINATION include/unity
)