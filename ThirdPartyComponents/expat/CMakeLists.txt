#
# expat - for newer releases, https://github.com/libexpat/libexpat/releases
#
set (version_ 2_8_2)

set (args_ -DEXPAT_SHARED_LIBS=OFF -DEXPAT_BUILD_EXAMPLES=OFF -DEXPAT_BUILD_TESTS=OFF
    -DEXPAT_DEBUG_POSTFIX= -DEXPAT_RELEASE_POSTFIX=) # one name in every configuration, which Exiv2's FindEXPAT finds
if (MSVC)
    # else expat (2_8_2; not 2_5_0) builds for the DLL runtime, whatever the toolchain file says, and what links it with the
    # static one lacks __imp_rand_s and __imp__fdclass
    list (APPEND args_ -DEXPAT_MSVC_STATIC_CRT=ON)
endif ()

# InitializeOpenEntityList: processEntity () sets openEntityList in each real case of its switch, but guards the default only
# by assert (0) - so in Release, MSVC warns of a path that uses it uninitialized (C4701, C4703, at link-time code
# generation). None does: each caller passes one of the three EntityType values.
IPAMThirdPartyComponent (expat
    URL https://github.com/libexpat/libexpat/archive/refs/tags/R_${version_}.zip
    SHA256 cbcb939b4364877997afbf351ef18d2a0cf885329a8754b9d68759c485c891d3
    ARCHIVE R_${version_}.zip
    SOURCE_SUBDIR expat
    PATCHES expat/lib/xmlparse.c InitializeOpenEntityList.Patch
    CMAKE_ARGS ${args_}
    LIBRARY libexpat
)
