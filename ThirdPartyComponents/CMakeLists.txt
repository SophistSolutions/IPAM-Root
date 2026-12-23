#
# The third-party components IPAM uses beyond Stroika's own: expat and Exiv2, which only ImportMetadata and its test link.
# Each is built by its own CMake build, as part of IPAM's, before what links it, and installed into the configuration's
# Builds directory, beside Stroika's.
#
include (ExternalProject)

# patch: on Windows, beside the bash the configuration uses (MSYS2's or Cygwin's)
cmake_path (GET STROIKA_BASH PARENT_PATH bashDirectory_)
find_program (IPAM_PATCH patch HINTS "${bashDirectory_}" REQUIRED)

# What each component's own CMake build is given, as Stroika gives its components': the configuration's toolchain file (its
# compilers, flags and MSVC runtime - which a build takes with the CMP0091 and CMP0141 policies NEW), and its Builds
# directory to install into, where it finds the components it uses too.
set (componentArgs_ "-DCMAKE_TOOLCHAIN_FILE=${CMAKE_TOOLCHAIN_FILE}" "-DCMAKE_INSTALL_PREFIX=${STROIKA_BUILDS_DIR}"
    -DCMAKE_INSTALL_LIBDIR=lib "-DCMAKE_PREFIX_PATH=${STROIKA_BUILDS_DIR}" -DCMAKE_POLICY_DEFAULT_CMP0091=NEW
    -DCMAKE_POLICY_DEFAULT_CMP0141=NEW)
if (MSVC)
    list (APPEND componentArgs_ "-DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}")
else ()
    # None: no flags but the configuration's - and -DNDEBUG where its assertions are off
    set (ndebug_)
    if (NOT STROIKA_ASSERTIONS_ENABLED)
        set (ndebug_ " -DNDEBUG")
    endif ()
    list (APPEND componentArgs_ -DCMAKE_BUILD_TYPE=None "-DCMAKE_C_FLAGS=${CMAKE_C_FLAGS}${ndebug_}"
        "-DCMAKE_CXX_FLAGS=${CMAKE_CXX_FLAGS}${ndebug_}")
endif ()

#
# IPAMThirdPartyComponent (<name> URL <url> SHA256 <hash> ARCHIVE <file> LIBRARY <library> [SOURCE_SUBDIR <directory>]
#                          [PATCHES (<file> <patch>)...] [CMAKE_ARGS <arg>...] [DEPENDS <component>...]
#                          [LINK_LIBRARIES <library>...])
#
# The component <name>, from the archive at the URL (kept as ARCHIVE in Origs-Cache/, so downloaded once): each patch, in the
# calling directory's Patches/, applied to its file; built with the arguments above and CMAKE_ARGS, after the components it
# DEPENDS on; and installed. LIBRARY is what it installs, in lib/, less its suffix: the target <name>, to link with, which
# brings LINK_LIBRARIES. It is built again when its URL, a patch or an argument changes. Its steps' logs are in
# IntermediateFiles/<configuration>/ThirdPartyComponents/<name>/; a step that fails shows its own.
#
function (IPAMThirdPartyComponent name)
    cmake_parse_arguments (PARSE_ARGV 1 arg "" "URL;SHA256;ARCHIVE;LIBRARY;SOURCE_SUBDIR"
        "PATCHES;CMAKE_ARGS;DEPENDS;LINK_LIBRARIES")
    set (library_ "${STROIKA_BUILDS_DIR}lib/${arg_LIBRARY}${CMAKE_STATIC_LIBRARY_SUFFIX}")
    set (patches_)
    set (patchCommand_)
    while (arg_PATCHES)
        list (POP_FRONT arg_PATCHES file_ patch_)
        set (patch_ "${CMAKE_CURRENT_SOURCE_DIR}/Patches/${patch_}")
        list (APPEND patches_ "${patch_}")
        list (APPEND patchCommand_ COMMAND "${IPAM_PATCH}" -p0 "<SOURCE_DIR>/${file_}" "${patch_}")
    endwhile ()
    list (TRANSFORM arg_DEPENDS PREPEND build-)
    cmake_path (GET CMAKE_TOOLCHAIN_FILE PARENT_PATH configurationDir_)
    ExternalProject_Add (build-${name}
        URL "${arg_URL}"
        URL_HASH SHA256=${arg_SHA256}
        DOWNLOAD_DIR "${PROJECT_SOURCE_DIR}/ThirdPartyComponents/Origs-Cache"
        DOWNLOAD_NAME "${arg_ARCHIVE}"
        DOWNLOAD_NO_PROGRESS ON
        TLS_VERIFY ON
        PREFIX "${CMAKE_CURRENT_BINARY_DIR}"
        SOURCE_DIR "${CMAKE_CURRENT_BINARY_DIR}/src"
        SOURCE_SUBDIR "${arg_SOURCE_SUBDIR}"
        BINARY_DIR "${CMAKE_CURRENT_BINARY_DIR}/build"
        STAMP_DIR "${CMAKE_CURRENT_BINARY_DIR}/stamp"
        PATCH_COMMAND "${CMAKE_COMMAND}" -E true ${patchCommand_}
        CMAKE_ARGS ${componentArgs_} ${arg_CMAKE_ARGS}
        # the install step's, not the build step's: what links it is then linked again in the build that rebuilds it
        INSTALL_BYPRODUCTS "${library_}"
        DEPENDS ${arg_DEPENDS}
        LOG_DIR "${configurationDir_}/ThirdPartyComponents/${name}"
        LOG_DOWNLOAD ON
        LOG_PATCH ON
        LOG_CONFIGURE ON
        LOG_BUILD ON
        LOG_INSTALL ON
        LOG_OUTPUT_ON_FAILURE ON
    )
    if (patches_)
        # a changed patch: from the download step, which extracts the sources afresh, as each patch applies to the original
        ExternalProject_Add_StepDependencies (build-${name} download ${patches_})
    endif ()

    add_library (${name} STATIC IMPORTED GLOBAL)
    set_target_properties (${name} PROPERTIES
        IMPORTED_LOCATION "${library_}"
        INTERFACE_INCLUDE_DIRECTORIES "${STROIKA_BUILDS_DIR}include"
        INTERFACE_LINK_LIBRARIES "${arg_LINK_LIBRARIES}"
    )
    add_dependencies (${name} build-${name})
endfunction ()

add_subdirectory (expat)
add_subdirectory (Exiv2)
