add_library(pyUsdMedia SHARED
    module.cpp
    wrapAssetPreviewsAPI.cpp
    wrapAuthorshipAPI.cpp
    wrapSpatialAudio.cpp
    wrapTokens.cpp
)

set_target_properties(pyUsdMedia
    PROPERTIES
        PREFIX ""
        OUTPUT_NAME _usdMedia
        RUNTIME_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdMedia"
        LIBRARY_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdMedia"
        ARCHIVE_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdMedia"
        POSITION_INDEPENDENT_CODE ON
)

target_include_directories(pyUsdMedia
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

target_link_libraries(pyUsdMedia
    PUBLIC
        usdMedia
        pxr::boost-python
)

if(NOT WIN32)
    set(_rpath_prefix "$ORIGIN")
    if(APPLE)
        set(_rpath_prefix "@loader_path")
    endif()

    if(SKBUILD)
        set(_pyUsdMedia_rpath "${_rpath_prefix}/../.libs")
    else()
        file(RELATIVE_PATH _pyUsdMedia_libdir_rel
            "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdMedia"
            "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}"
        )
        set(_pyUsdMedia_rpath "${_rpath_prefix}/${_pyUsdMedia_libdir_rel}")
    endif()

    set_target_properties(pyUsdMedia PROPERTIES INSTALL_RPATH "${_pyUsdMedia_rpath}")
    if(NOT SKBUILD)
        set_target_properties(pyUsdMedia PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
    endif()
endif()

if(WIN32)
    set_target_properties(pyUsdMedia PROPERTIES SUFFIX ".pyd")
elseif(APPLE)
    set_target_properties(pyUsdMedia PROPERTIES SUFFIX ".so")
endif()

if(MSVC)
    target_compile_options(pyUsdMedia PRIVATE /bigobj)
endif()

target_compile_definitions(
    pyUsdMedia
    PRIVATE
        BOOST_BIND_GLOBAL_PLACEHOLDERS
        BOOST_PYTHON_NO_PY_SIGNATURES
        MFB_PACKAGE_MODULE=UsdMedia
        MFB_PACKAGE_NAME=usdMedia
        MFB_ALT_PACKAGE_NAME=usdMedia
)

file(
    GENERATE
    OUTPUT "$<TARGET_FILE_DIR:pyUsdMedia>/__init__.py"
    INPUT "__init__.py"
)

install(
    TARGETS pyUsdMedia EXPORT ${PROJECT_NAME}
    LIBRARY DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdMedia
    RUNTIME DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdMedia
)
install(
    FILES __init__.py
    DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdMedia
)
