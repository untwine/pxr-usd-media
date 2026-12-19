configure_file(
    pxr/usdMedia/pxr.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdMedia/pxr.h
    @ONLY
)

add_library(usdMedia
    pxr/usdMedia/assetPreviewsAPI.cpp
    pxr/usdMedia/authorshipAPI.cpp
    pxr/usdMedia/spatialAudio.cpp
    pxr/usdMedia/tokens.cpp
)

target_include_directories(usdMedia
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

# Compile features can only raise the effective standard, so this can't be
# undercut by a toolchain file that pre-sets CMAKE_CXX_STANDARD lower.
target_compile_features(usdMedia PUBLIC cxx_std_17)

target_link_libraries(usdMedia
    PUBLIC
        pxr::tf
        pxr::vt
        pxr::sdf
        pxr::usd
        pxr::usdGeom
)

if(SKBUILD AND APPLE)
    set_target_properties(usdMedia PROPERTIES INSTALL_RPATH "@loader_path")
elseif(SKBUILD AND NOT WIN32)
    set_target_properties(usdMedia PROPERTIES INSTALL_RPATH "$ORIGIN")
elseif(NOT WIN32)
    set_target_properties(usdMedia PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
endif()

if(BUILD_PYTHON_BINDINGS)
    target_sources(usdMedia
        PRIVATE
            pxr/usdMedia/moduleDeps.cpp
    )

    target_link_libraries(usdMedia
        PUBLIC
            pxr::boost-python
    )

    add_subdirectory(python)
endif()

if (ENABLE_PRECOMPILED_HEADERS)
    target_precompile_headers(usdMedia
        PRIVATE
            pxr/usdMedia/pch.h
    )
endif()

if(MSVC)
    target_compile_options(usdMedia PRIVATE /bigobj)
endif()

set_target_properties(usdMedia
    PROPERTIES
        POSITION_INDEPENDENT_CODE ON
        OUTPUT_NAME "PxrUsdMedia"
)

target_compile_definitions(usdMedia
    PRIVATE
        USDMEDIA_EXPORTS=1
        MFB_PACKAGE_MODULE=UsdMedia
        MFB_PACKAGE_NAME=usdMedia
        MFB_ALT_PACKAGE_NAME=usdMedia
)

if(SKBUILD)
    set(_lib_prefix "../../.libs/")
    set(_build_dir "../pluginfo/usdMedia/resources")
else()
    set(_lib_prefix "../../")
    set(_build_dir "usd/usdMedia/resources")
endif()

set(PLUG_INFO_LIBRARY_PATH "${_lib_prefix}$<TARGET_FILE_NAME:usdMedia>")
configure_file(pxr/usdMedia/plugInfo.json plugInfo.json @ONLY)

file(
    GENERATE
    OUTPUT "$<TARGET_FILE_DIR:usdMedia>/usd/usdMedia/resources/plugInfo_$<CONFIG>.json"
    INPUT "${CMAKE_CURRENT_BINARY_DIR}/plugInfo.json"
)

# The schema registry reads generatedSchema.usda next to plugInfo.json.
add_custom_command(TARGET usdMedia POST_BUILD
    COMMAND "${CMAKE_COMMAND}" -E copy_if_different
        "${CMAKE_CURRENT_SOURCE_DIR}/pxr/usdMedia/generatedSchema.usda"
        "$<TARGET_FILE_DIR:usdMedia>/usd/usdMedia/resources/generatedSchema.usda"
)

install(
    FILES "$<TARGET_FILE_DIR:usdMedia>/usd/usdMedia/resources/plugInfo_$<CONFIG>.json"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
    RENAME plugInfo.json
)

install(
    FILES pxr/usdMedia/generatedSchema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
)

install(
    FILES pxr/usdMedia/schema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}/usdMedia"
)

target_sources(usdMedia
    PUBLIC
        FILE_SET public_headers
        TYPE HEADERS
        BASE_DIRS
            ${CMAKE_CURRENT_SOURCE_DIR}
            ${CMAKE_CURRENT_BINARY_DIR}
        FILES
            ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdMedia/pxr.h
            pxr/usdMedia/api.h
            pxr/usdMedia/assetPreviewsAPI.h
            pxr/usdMedia/authorshipAPI.h
            pxr/usdMedia/spatialAudio.h
            pxr/usdMedia/tokens.h
)

install(
    TARGETS usdMedia EXPORT ${PROJECT_NAME}
    FILE_SET public_headers
    RUNTIME DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

install(EXPORT ${PROJECT_NAME}
    FILE pxr-usd-media-targets.cmake
    NAMESPACE pxr::
    DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/cmake/pxr-usd-media
)
