#
# The library libIPAM, in the top of the configuration's Builds directory: libIPAM.lib with Visual Studio, else libIPAM.a.
# What links it includes its headers from IPAM's top directory ("LibIPAM/Metadata/Document.h").
#
add_library (libIPAM STATIC
    Common/Geolocation.cpp
    Metadata/Document.cpp
)
target_include_directories (libIPAM PUBLIC "${PROJECT_SOURCE_DIR}")
target_link_libraries (libIPAM PUBLIC Stroika::Frameworks)
# the generator expression: as IPAMProgram's
set_target_properties (libIPAM PROPERTIES PREFIX lib OUTPUT_NAME IPAM ARCHIVE_OUTPUT_DIRECTORY "${STROIKA_BUILDS_DIR}$<0:>")
