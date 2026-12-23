#
# Exiv2 - for newer releases, https://github.com/Exiv2/exiv2/releases
#
set (version_ 0.28.9)

# BMFF: HEIC, AVIF and other such files (https://github.com/Exiv2/exiv2#BMFF). Off: what needs a library IPAM does not build
set (args_ -DBUILD_SHARED_LIBS=OFF -DEXIV2_ENABLE_BMFF=ON -DEXIV2_ENABLE_BROTLI=OFF -DEXIV2_ENABLE_NLS=OFF
    -DEXIV2_ENABLE_INIH=OFF)
set (patches_)
set (systemLibraries_)
if (MSVC)
    # the static C runtime, as all it links with has: else its cmake/compilerFlags.cmake turns /MT into /MD
    list (APPEND args_ -DEXIV2_ENABLE_DYNAMIC_RUNTIME=OFF)
    # Stroika's static zlib, libzs[d].lib: else FindZLIB takes a DLL's import library, where there is one too
    list (APPEND args_ -DZLIB_USE_STATIC_LIBS=ON)
    # WIN32: its xmpsdk needs it, or includes <pthread.h>. XML_STATIC: expat is static, which FindEXPAT does not say - else
    # LNK4217 for each expat function it calls. The warnings, Exiv2's own: with link-time code generation, each program that
    # links Exiv2 would give them again.
    list (APPEND args_ "-DCMAKE_C_FLAGS=-DWIN32 -DXML_STATIC" "-DCMAKE_CXX_FLAGS=-DWIN32 -DXML_STATIC -wd4701 -wd4702 -wd4706")
    # KillCompilerFlagChange...: Exiv2 sets CMAKE_CXX_FLAGS_DEBUG afresh, dropping the configuration's flags -
    # -fsanitize=address among them, and then linking it with IPAM fails (LNK2038, mismatch for annotate_string).
    # FileIoOpensUTF8NamesOnWindows: Exiv2 0.28 opens a file by its narrow name, which the C runtime reads in the code page -
    # that cannot name every file. This opens a UTF-8 name by its wide name, as proposed for 0.28.x in
    # https://github.com/Exiv2/exiv2/pull/9558. A version without such a fix fails Tests/ImportMetadataTool (a photo named
    # outside the code page).
    list (APPEND patches_
        cmake/compilerFlags.cmake Patch-KillCompilerFlagChangeBreakingStaticLibsWindoze.Patch
        src/basicio.cpp FileIoOpensUTF8NamesOnWindows.Patch
    )
    list (APPEND systemLibraries_ psapi) # its version.cpp calls EnumProcessModules
endif ()

IPAMThirdPartyComponent (exiv2
    URL https://github.com/Exiv2/exiv2/archive/refs/tags/v${version_}.zip
    SHA256 c45569c2822b6a4d200f3232338551f82e44104e684c76ecc955d0b785d20fbc
    ARCHIVE Exiv2_${version_}.zip
    PATCHES ${patches_}
    CMAKE_ARGS ${args_}
    DEPENDS expat
    LIBRARY ${CMAKE_STATIC_LIBRARY_PREFIX}exiv2
    LINK_LIBRARIES expat ZLIB::ZLIBSTATIC ${systemLibraries_}
)
