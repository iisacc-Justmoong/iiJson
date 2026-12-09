cmake_minimum_required(VERSION 3.31)
project(iiJson VERSION 0.1.2 LANGUAGES CXX)
set(iiJson_SPDX_LICENSE "Apache-2.0")
include(./cmake/ModuleImports.cmake)
option(BUILD_SHARED_LIBS "Build iiJson shared libraries" ON)
include(GNUInstallDirs)
include(CMakePackageConfigHelpers)
include(CTest)
find_package(Python3 3.9 REQUIRED COMPONENTS Interpreter)
set(_json_public_headers
    "${CMAKE_CURRENT_SOURCE_DIR}/src/Json.h" "${CMAKE_CURRENT_SOURCE_DIR}/src/Value.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/Schema/Schema.h" "${CMAKE_CURRENT_SOURCE_DIR}/src/Ontology/Ontology.h")
foreach(_header IN LISTS _json_public_headers)
    get_filename_component(_name "${_header}" NAME)
    file(GENERATE OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/include/iiJson/${_name}"
        CONTENT "#pragma once\n#include \"${_header}\"\n")
endforeach()
add_library(iiJson src/Json.cpp src/Value.cpp src/Schema/Schema.cpp src/Schema/SchemaDefinition.cpp)
add_library(iiJson::iiJson ALIAS iiJson)
add_library(iiJsonOntology src/Ontology/Ontology.cpp src/Ontology/OntologyCodec.cpp src/Ontology/Snapshot.cpp)
add_library(iiJson::Ontology ALIAS iiJsonOntology)
set_target_properties(iiJsonOntology PROPERTIES EXPORT_NAME Ontology CXX_EXTENSIONS OFF POSITION_INDEPENDENT_CODE ON)
target_link_libraries(iiJsonOntology PUBLIC iiJson::iiJson)
target_compile_features(iiJson PUBLIC cxx_std_23)
target_include_directories(iiJson PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/include> $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)
set_target_properties(iiJson PROPERTIES CXX_EXTENSIONS OFF POSITION_INDEPENDENT_CODE ON)
add_custom_target(iiJsonBoundary ALL COMMAND "${Python3_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/tests/boundary.py" "${CMAKE_CURRENT_SOURCE_DIR}" VERBATIM)
add_dependencies(iiJson iiJsonBoundary)
if(MSVC)
    target_compile_options(iiJson PUBLIC /utf-8)
endif()
if(BUILD_SHARED_LIBS)
    set_target_properties(iiJson PROPERTIES WINDOWS_EXPORT_ALL_SYMBOLS ON)
    if(CMAKE_SYSTEM_NAME STREQUAL "iOS")
        set_target_properties(iiJson PROPERTIES FRAMEWORK TRUE FRAMEWORK_VERSION A
            MACOSX_FRAMEWORK_IDENTIFIER "com.iisacc.iiJson")
    elseif(APPLE)
        set_property(TARGET iiJson APPEND PROPERTY INSTALL_RPATH "@loader_path")
    elseif(UNIX AND NOT EMSCRIPTEN)
        set_property(TARGET iiJson APPEND PROPERTY INSTALL_RPATH "$ORIGIN")
    endif()
    set_target_properties(iiJsonOntology PROPERTIES WINDOWS_EXPORT_ALL_SYMBOLS ON)
    if(CMAKE_SYSTEM_NAME STREQUAL "iOS")
        set_target_properties(iiJsonOntology PROPERTIES FRAMEWORK TRUE FRAMEWORK_VERSION A
            MACOSX_FRAMEWORK_IDENTIFIER "com.iisacc.iiJsonOntology")
    elseif(APPLE)
        set_property(TARGET iiJsonOntology APPEND PROPERTY INSTALL_RPATH "@loader_path")
    elseif(UNIX AND NOT EMSCRIPTEN)
        set_property(TARGET iiJsonOntology APPEND PROPERTY INSTALL_RPATH "$ORIGIN")
    endif()
endif()

if(BUILD_TESTING)
    if(WIN32)
        add_library(iiJsonWindowsHeaderMacros OBJECT tests/windows_header_macros.cpp)
        target_link_libraries(iiJsonWindowsHeaderMacros PRIVATE iiJson::iiJson)
    endif()
    add_test(NAME iiJson.SourceLayout COMMAND "${CMAKE_COMMAND}"
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}" -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/source_layout.cmake")
    add_test(NAME iiJson.License COMMAND "${CMAKE_COMMAND}"
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}"
        "-DPACKAGE_CONFIG=${CMAKE_CURRENT_BINARY_DIR}/iiJsonConfig.cmake"
        -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/license.cmake")
    add_executable(iiJson_contracts tests/contracts.cpp)
    target_link_libraries(iiJson_contracts PRIVATE iiJson::iiJson)
    add_test(NAME iiJson.Contracts COMMAND iiJson_contracts)
    add_executable(iiJson_duplicate_policy tests/duplicate_policy.cpp)
    target_link_libraries(iiJson_duplicate_policy PRIVATE iiJson::iiJson)
    add_test(NAME iiJson.DuplicatePolicy COMMAND iiJson_duplicate_policy)
    add_executable(iiJson_independent_value tests/independent_value.cpp)
    target_link_libraries(iiJson_independent_value PRIVATE iiJson::iiJson)
    add_test(NAME iiJson.IndependentValue COMMAND iiJson_independent_value)
    add_executable(iiJson_schema_contracts tests/schema.cpp)
    target_link_libraries(iiJson_schema_contracts PRIVATE iiJson::iiJson)
    add_test(NAME iiJson.Schema COMMAND iiJson_schema_contracts)
    add_executable(iiJson_schema_definition tests/schema-definition.cpp)
    target_link_libraries(iiJson_schema_definition PRIVATE iiJson::iiJson)
    add_test(NAME iiJson.SchemaDefinition COMMAND iiJson_schema_definition)
    add_executable(iiJson_ontology tests/ontology.cpp)
    target_link_libraries(iiJson_ontology PRIVATE iiJson::Ontology)
    add_test(NAME iiJson.Ontology COMMAND iiJson_ontology)
    add_executable(iiJson_domain_example example/domain-schema.cpp)
    target_link_libraries(iiJson_domain_example PRIVATE iiJson::iiJson)
    add_test(NAME iiJson.DomainExample COMMAND iiJson_domain_example)
    add_executable(iiJson_legacy_duplicate_example example/legacy-duplicate-policy.cpp)
    target_link_libraries(iiJson_legacy_duplicate_example PRIVATE iiJson::iiJson)
    add_test(NAME iiJson.LegacyDuplicateExample COMMAND iiJson_legacy_duplicate_example)
    add_executable(iiJson_ontology_example example/creation-ontology.cpp)
    target_link_libraries(iiJson_ontology_example PRIVATE iiJson::Ontology)
    add_test(NAME iiJson.OntologyExample COMMAND iiJson_ontology_example)
    add_test(NAME iiJson.Boundary COMMAND "${Python3_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/tests/boundary.py" "${CMAKE_CURRENT_SOURCE_DIR}")
endif()
install(TARGETS iiJson iiJsonOntology EXPORT iiJsonTargets ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR} RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    FRAMEWORK DESTINATION ${CMAKE_INSTALL_LIBDIR})
install(FILES
    src/Json.h
    src/Value.h
    src/Schema/Schema.h
    src/Ontology/Ontology.h
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/iiJson)
install(EXPORT iiJsonTargets NAMESPACE iiJson:: DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/iiJson)
configure_package_config_file(cmake/iiJsonConfig.cmake.in "${CMAKE_CURRENT_BINARY_DIR}/iiJsonConfig.cmake" INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/iiJson)
write_basic_package_version_file("${CMAKE_CURRENT_BINARY_DIR}/iiJsonConfigVersion.cmake" VERSION ${PROJECT_VERSION} COMPATIBILITY SameMajorVersion)
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/iiJsonConfig.cmake" "${CMAKE_CURRENT_BINARY_DIR}/iiJsonConfigVersion.cmake" DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/iiJson)
install(FILES README.md LICENSE NOTICE DESTINATION ${CMAKE_INSTALL_DATADIR}/iiJson)

install(DIRECTORY docs/ DESTINATION ${CMAKE_INSTALL_DATADIR}/iiJson/docs
    PATTERN "*.iisacc-preview" EXCLUDE PATTERN ".iisacc-temporary.lock" EXCLUDE PATTERN ".DS_Store" EXCLUDE)
install(DIRECTORY example/ DESTINATION ${CMAKE_INSTALL_DATADIR}/iiJson/example
    PATTERN "*.iisacc-preview" EXCLUDE PATTERN ".iisacc-temporary.lock" EXCLUDE PATTERN ".DS_Store" EXCLUDE)

if(BUILD_TESTING AND BUILD_SHARED_LIBS AND NOT CMAKE_CROSSCOMPILING)
    add_test(NAME iiJson.shared_link COMMAND "${CMAKE_COMMAND}"
        "-DIMAGE=$<TARGET_FILE:iiJson_ontology>" "-DEXPECTED=$<TARGET_FILE:iiJsonOntology>"
        -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/shared_link.cmake")
endif()
