#
# IPAM, built on Stroika - its CMake package (find_package (Stroika)), for one of Stroika's configurations, by that
# configuration's preset (CMakeUserPresets.json, beside this file, which Stroika writes as it applies the configuration):
#     cmake --preset <configuration>
#     cmake --build --preset <configuration>
#     ctest --preset <configuration>
# make CONFIGURATION=<configuration> all does the first two, once it has built Stroika's libraries for the configuration.
#
cmake_minimum_required (VERSION 3.26) # for ExternalProject_Add's INSTALL_BYPRODUCTS (ThirdPartyComponents/CMakeLists.txt)
project (IPAM LANGUAGES C CXX)

find_package (Stroika REQUIRED)

enable_testing ()

#
# IPAMProgram (<name> [TEST] SOURCES <file>... LIBRARIES <target>...)
#
# The program <name>, in the configuration's Builds directory where its directory is in IPAM (e.g.
# IPAM/Tools/TagStats/TagStats). TEST: ctest runs it, as a regression test.
#
function (IPAMProgram name)
    cmake_parse_arguments (PARSE_ARGV 1 arg "TEST" "" "SOURCES;LIBRARIES")
    add_executable (${name} ${arg_SOURCES})
    target_link_libraries (${name} PRIVATE ${arg_LIBRARIES})
    # a generator expression, though empty, keeps a Visual Studio generator from adding a directory for the build type
    cmake_path (RELATIVE_PATH CMAKE_CURRENT_SOURCE_DIR BASE_DIRECTORY "${PROJECT_SOURCE_DIR}" OUTPUT_VARIABLE path_)
    set_target_properties (${name} PROPERTIES RUNTIME_OUTPUT_DIRECTORY "${STROIKA_BUILDS_DIR}IPAM/${path_}$<0:>")
    StroikaCopyFilesToExeDir (${name})
    if (arg_TEST)
        add_test (NAME ${name} COMMAND ${name})
    endif ()
endfunction ()

add_subdirectory (ThirdPartyComponents)
add_subdirectory (LibIPAM)
add_subdirectory (Tools/ImportMetadata)
add_subdirectory (Tools/TagStats)
add_subdirectory (API-Server)
add_subdirectory (Tests/Geolocation)
add_subdirectory (Tests/ImportMetadataTool)
add_subdirectory (Tests/Metadata)
