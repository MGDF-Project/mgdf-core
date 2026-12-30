cmake_minimum_required(VERSION 3.20)

project(MGDF
    VERSION 0.1.0
    DESCRIPTION "Macri Game Development Framework — pure C++20 ECS + engine"
    HOMEPAGE_URL "https://github.com/MGDF-Project/mgdf-core"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(MGDF_BUILD_TESTS "Build MGDF test suite" ON)
option(MGDF_INSTALL     "Generate install/export" ON)
option(MGDF_WERROR      "Treat warnings as errors" OFF)

if(MSVC)
    add_compile_options(/W4 /permissive-)
    if(MGDF_WERROR)
        add_compile_options(/WX)
    endif()
else()
    add_compile_options(-Wall -Wextra -Wpedantic)
    if(MGDF_WERROR)
        add_compile_options(-Werror)
    endif()
endif()

if(MGDF_BUILD_TESTS)
    enable_testing()
    include(FetchContent)
    FetchContent_Declare(Catch2
        GIT_REPOSITORY https://github.com/catchorg/Catch2.git
        GIT_TAG        v3.5.2
        EXCLUDE_FROM_ALL
    )
    FetchContent_MakeAvailable(Catch2)
endif()

add_subdirectory(src/domain)

if(MGDF_BUILD_TESTS)
    add_subdirectory(tests)
endif()

if(MGDF_INSTALL)
    include(GNUInstallDirs)
    include(CMakePackageConfigHelpers)

    install(EXPORT MGDFTargets
        FILE      mgdf-targets.cmake
        NAMESPACE mgdf::
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/mgdf
    )

    configure_package_config_file(
        cmake/mgdf-config.cmake.in
        ${CMAKE_CURRENT_BINARY_DIR}/mgdf-config.cmake
        INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/mgdf
    )

    write_basic_package_version_file(
        ${CMAKE_CURRENT_BINARY_DIR}/mgdf-config-version.cmake
        VERSION       ${PROJECT_VERSION}
        COMPATIBILITY SameMajorVersion
    )

    install(FILES
        ${CMAKE_CURRENT_BINARY_DIR}/mgdf-config.cmake
        ${CMAKE_CURRENT_BINARY_DIR}/mgdf-config-version.cmake
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/mgdf
    )

    install(FILES LICENSE DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/licenses/mgdf)
endif()