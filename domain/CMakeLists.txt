add_library(mgdf-domain)
add_library(mgdf::domain ALIAS mgdf-domain)

target_sources(mgdf-domain PRIVATE
    ComponentManager.cpp
    EntityManager.cpp
    utils/Logger.cpp
)

target_include_directories(mgdf-domain PUBLIC
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

target_compile_features(mgdf-domain PUBLIC cxx_std_20)

if(MGDF_INSTALL)
    install(TARGETS mgdf-domain
        EXPORT      MGDFTargets
        ARCHIVE     DESTINATION ${CMAKE_INSTALL_LIBDIR}
        LIBRARY     DESTINATION ${CMAKE_INSTALL_LIBDIR}
        RUNTIME     DESTINATION ${CMAKE_INSTALL_BINDIR}
        INCLUDES    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
    )
    install(DIRECTORY ${PROJECT_SOURCE_DIR}/include/mgdf/domain
        DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/mgdf
    )
endif()