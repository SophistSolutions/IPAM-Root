#
#
export TOP_ROOT	?=$(shell realpath ../../)/
StroikaSourceRoot		:=	$(TOP_ROOT)ThirdPartyComponents/Stroika/StroikaRoot/

include $(StroikaSourceRoot)/Build/Lib/Make/SharedMakeVariables-Default.mk

ifneq ($(CONFIGURATION),)
include $(StroikaSourceRoot)Build/Lib/Make/Makefile-CMake-Common.mk
endif

.PHONY:	all clean clobber check doBuilds_

#
# CHECK FOR UPDATED VERSIONS https://github.com/Exiv2/exiv2/releases
#
#		NOTE - main not a real release number - so this isn't safe. Floating version
#		But they dont appear to have done a release since fixing the auto_ptr stuff
VERSION=0.28.9
# VERSION=main
# VERSION=3dd881fb122835605ba011413ec86c121101d131
# VERSION=0.27.5

ZIPPEDFILE=../Origs-Cache/Exiv2_$(VERSION).zip


PER_CONFIGURATION_BUILDS_DIR:=${StroikaPlatformTargetBuildDir}
# PER_CONFIGURATION_BUILDS_DIR:=$(shell realpath --canonicalize-missing ../../Builds/$(CONFIGURATION)/)/

#lose trailing / on PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_ because on macos make THATDIR doesn't work with trailing slash (old WEIRD_MACOS_MAKEFILE_DIR_BUG -  MacOS XCode 10 - GNU Make 3.81)
PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_:=$(shell realpath --canonicalize-missing $(StroikaIntermediateFilesRoot)$(CONFIGURATION)/ThirdPartyComponents/Exiv2)

OUTPUT_WORKDIR_PRETTYNAME="$(shell $(StroikaSourceRoot)Build/Scripts/SubstituteBackVariables "$(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/")"


#
#
#
FETCHURLS=
FETCHURLS+=https://github.com/Exiv2/exiv2/archive/refs/tags/v$(VERSION).zip
FETCHURLS+=https://github.com/Exiv2/exiv2/archive/$(VERSION).zip
FETCHURLS+=https://github.com/Exiv2/exiv2/archive/refs/heads/$(VERSION).zip




PRODUCED_OUTPUT_ARTIFACTS=	\
	$(PER_CONFIGURATION_BUILDS_DIR)include/exiv2/value.hpp

ifeq (Unix,$(BuildPlatform))
PRODUCED_OUTPUT_ARTIFACTS+=	\
	$(PER_CONFIGURATION_BUILDS_DIR)lib/libexiv2.a
endif
ifeq (VisualStudio.Net,$(findstring VisualStudio.Net,$(BuildPlatform)))
PRODUCED_OUTPUT_ARTIFACTS+=	\
	$(PER_CONFIGURATION_BUILDS_DIR)lib/exiv2${LIB_SUFFIX}
endif

ifneq ($(CONFIGURATION),)
CMAKE_CURRENT_SOURCE_DIR:=$(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)
CMAKE_CURRENT_SOURCE_DIR:=$(shell realpath --canonicalize-missing $(CMAKE_CURRENT_SOURCE_DIR) )
CMAKE_CURRENT_SOURCE_DIR:=$(call FUNCTION_CONVERT_FILEPATH_TO_COMPILER_NATIVE,$(CMAKE_CURRENT_SOURCE_DIR))
endif

# Avoid having warnings leak from here to linking code when Exiv is used (linktime codegen) --LGP 2022-01-18
ifeq (VisualStudio.Net,$(findstring VisualStudio.Net,$(BuildPlatform)))
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Release\ThirdPartyComponents\Exiv2\src\basicio.cpp(746) : warning C4706: assignment within conditional expression
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Release\ThirdPartyComponents\Exiv2\src\basicio.cpp(321) : warning C4706: assignment within conditional expression
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Release\ThirdPartyComponents\Exiv2\src\xmp.cpp(389) : warning C4702: unreachable code
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Release\ThirdPartyComponents\Exiv2\src\pgfimage.cpp(207) : warning C4706: assignment within conditional expression
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Release\ThirdPartyComponents\Exiv2\src\basicio.cpp(406) : warning C4701: potentially uninitialized local variable 'buf2' used
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Release\ThirdPartyComponents\Exiv2\src\jpgimage.cpp(917) : warning C4706: assignment within conditional expression
CXXFLAGS+= -wd4701
CXXFLAGS+= -wd4702
CXXFLAGS+= -wd4706
endif


all:
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) "ThirdPartyComponents/Exiv2 $(VERSION) Build {$(CONFIGURATION)}:"
ifeq ($(CONFIGURATION),)
	@for i in `$(StroikaSourceRoot)Build/Scripts/GetConfigurations` ; do\
		$(MAKE) --no-print-directory all CONFIGURATION=$$i;\
	done
else
	@#make zippedfile even though a dependency on CURRENT and PRODUCED_ARTIFACTS for parallel-make so completed before either starts (else one sees file partly downloaded and proceeeds)
	@$(MAKE) --silent MAKE_INDENT_LEVEL=$$(($(MAKE_INDENT_LEVEL)+1)) $(ZIPPEDFILE)
	@$(StroikaSourceRoot)Build/Scripts/CheckValidConfiguration $(CONFIGURATION)
ifeq ($(PRODUCED_OUTPUT_ARTIFACTS),)
	$(error This makefile requires a recognized BuildPlatform)
endif
	@$(MAKE) --no-print-directory --silent MAKE_INDENT_LEVEL=$$(($(MAKE_INDENT_LEVEL)+1)) $(PRODUCED_OUTPUT_ARTIFACTS)
ifneq ($(QUICK_BUILD), 1)
	@$(MAKE) --no-print-directory --silent MAKE_INDENT_LEVEL=$$(($(MAKE_INDENT_LEVEL)+1)) CURRENT
endif
	@$(MAKE) --no-print-directory MAKE_INDENT_LEVEL=$$(($(MAKE_INDENT_LEVEL)+1))  check
endif

#ALL produced artifacts produced by the same thing. But if you try the same rule to make all, if parallel makes invoked on this, you get
#multiple tries to run the same rule. So remap all to making the first.
$(wordlist 2, 9999, $(PRODUCED_OUTPUT_ARTIFACTS)):	$(word 1,$(PRODUCED_OUTPUT_ARTIFACTS))

$(word 1,$(PRODUCED_OUTPUT_ARTIFACTS)):
ifeq ($(CONFIGURATION),)
	$(error This makefile requires a CONFIGURATION= parameter, or environment variable set)
endif
	@$(MAKE) --silent $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)
	@$(MAKE) --no-print-directory doBuilds_


clean:
ifeq ($(CONFIGURATION),)
	@rm -rf $(StroikaIntermediateFilesRoot)*/ThirdPartyComponents/Exiv2
else
	@rm -rf $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)
endif


clobber:	clean
ifeq ($(CONFIGURATION),)
	@rm -rf $(StroikaBuildsRoot)*/ThirdPartyComponents/lib/*Exiv2* $(StroikaBuildsRoot)*/ThirdPartyComponents/include/*Exiv2*
	@rm -rf CURRENT
else
	@rm -fr $(PRODUCED_OUTPUT_ARTIFACTS) $(PER_CONFIGURATION_BUILDS_DIR)include/Exiv2
endif


check:
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) -n "Exiv2 ${VERSION} - Checking ... "
ifeq ($(CONFIGURATION),)
	$(error This makefile requires a CONFIGURATION= parameter, or environment variable set)
endif
ifeq ($(PRODUCED_OUTPUT_ARTIFACTS),)
	$(error This makefile requires a recognized BuildPlatform)
endif
	@$(StroikaSourceRoot)Build/Scripts/CheckFileExists $(PRODUCED_OUTPUT_ARTIFACTS)
	@$(ECHO) " ThirdPartyComponents/Exiv2 -  [Succeeded]";


$(ZIPPEDFILE):
	if [ ! -e ../Origs-Cache ] ; then mkdir ../Origs-Cache; fi
	@MAKE_INDENT_LEVEL=$(MAKE_INDENT_LEVEL) $(StroikaSourceRoot)Build/Scripts/WebGet $(ZIPPEDFILE) $(FETCHURLS)


ORIGs CURRENT $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_):	$(ZIPPEDFILE)
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) `$(StroikaSourceRoot)Build/Scripts/SubstituteBackVariables "Exiv2 ${VERSION} - Extracting $(ZIPPEDFILE) to $@"` "... "
	@#NB: $@ must be created here - nothing else makes it, and mv/cp with a missing target dir just
	@#says "target ... is not a directory". rm -rf first so a stale tree cannot merge into the new one.
	@rm -rf $@ && mkdir -p $@
	@#cp -a, NOT mv: renaming a directory on Windows requires delete-sharing on every file beneath
	@#it, so any scanner holding one of the freshly-unzipped files fails the rename with EACCES
	@#("Permission denied"), on a different random subdirectory each run. cp only needs read access.
	@#Chain with && so a failed unzip/cp fails the recipe - with ';' the exit status came from the
	@#trailing rm and make happily built on a partially extracted tree (and left TMP_DIR to inspect).
	@TMP_DIR="$(shell mktemp -d ./tmp.XXXXXX)" ; \
	unzip -q $(ZIPPEDFILE) -d $${TMP_DIR} && \
	cp -a $${TMP_DIR}/exiv2-$(VERSION)/. $@/ && \
	rm -rf $${TMP_DIR}
ifeq (VisualStudio.Net,$(findstring VisualStudio.Net,$(BuildPlatform)))
	@#NB: this patch is NOT version-specific - every exiv2 we've used has cmake/compilerFlags.cmake
	@#hard-OVERWRITE CMAKE_CXX_FLAGS_DEBUG with "/MDd /Zi /Ob0 /Ox /Zo", throwing away everything
	@#Stroika passes in. Losing -MTd is caught by EXIV2_ENABLE_DYNAMIC_RUNTIME=OFF, but losing
	@#-fsanitize=address is silent: exiv2 then compiles with no ASAN container annotations, and
	@#linking it against IPAM fails with LNK2038 mismatch for annotate_string/vector/optional.
	if [ "$@" != "ORIGs" ] ; then \
		$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) "Exiv2 ${VERSION} - Patching ($@/PATCHING.OUT)... ";\
		patch -p0 $@/cmake/compilerFlags.cmake Patches/Patch-KillCompilerFlagChangeBreakingStaticLibsWindoze.Patch >> $@/PATCHING.OUT;\
	fi
	@#0.28.x calls GetModuleFileNameExA directly, so the TCHAR/UNICODE fixup is only for the older snapshot
ifeq ($(VERSION),3dd881fb122835605ba011413ec86c121101d131)
	if [ "$@" != "ORIGs" ] ; then \
		patch -p0 $@/src/futils.cpp Patches/BeCompatibleWithUNICODEAPIDefines.Patch >> $@/PATCHING.OUT;\
	fi
endif
	@#0.28.x opens a file by its narrow name, which the C runtime reads in the code page - that cannot name every
	@#file. This patch opens a UTF-8 name by its wide name, as proposed for 0.28.x in
	@#https://github.com/Exiv2/exiv2/pull/9558 - for this version only: a newer one without such a fix fails
	@#Tests/ImportMetadataTool (a photo named outside the code page), so carry the patch forward then.
ifeq ($(VERSION),0.28.9)
	if [ "$@" != "ORIGs" ] ; then \
		patch -p0 $@/src/basicio.cpp Patches/FileIoOpensUTF8NamesOnWindows.Patch >> $@/PATCHING.OUT;\
	fi
endif
endif



# Just because we don't build that library
CMAKE_ARGS+= -DEXIV2_ENABLE_BROTLI=OFF

# https://github.com/Exiv2/exiv2#BMFF
CMAKE_ARGS+= -DEXIV2_ENABLE_BMFF=ON



CMAKE_ARGS+= -DEXIV2_ENABLE_NLS=OFF
CMAKE_ARGS+= -DEXIV2_ENABLE_INIH=OFF

# I personally prefer static linking
CMAKE_ARGS+= -DBUILD_SHARED_LIBS=OFF

# Static libs must use the static CRT. Makefile-CMake-Common.mk already passes
# -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDebug; this just stops exiv2's own
# cmake/compilerFlags.cmake from rewriting /MT back to /MD behind our back.
# NB: expat MUST agree - see ThirdPartyComponents/expat/Makefile (EXPAT_MSVC_STATIC_CRT), or
# linking exiv2.exe fails with unresolved __imp_rand_s / __imp__fdclass.
CMAKE_ARGS+= -DEXIV2_ENABLE_DYNAMIC_RUNTIME=OFF

# cmake finds expat and zlib in CMAKE_INSTALL_PREFIX (Stroika's Builds/<CONFIG>/). But on Windows Stroika's zlib is both
# a DLL - z[d].lib its import library - and the static zs[d].lib, and FindZLIB takes the DLL's unless told (exiv2.exe then
# needs z[d].dll; libexiv2's users get zlib from zlib.pc, which names the static one). Told, it looks for zs[d] first
# (cmake 4.3, VS 2026's).
ifeq (VisualStudio.Net,$(findstring VisualStudio.Net,$(BuildPlatform)))
CMAKE_ARGS+= -DZLIB_USE_STATIC_LIBS=ON
endif



##
### not sure why this is needed?
# BUT AVOID THIS:
#   XMPUtils-FileInfo.cpp
#   XMPUtils.cpp
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\XMPCore_Impl.hpp(29,11): fatal  error C1083: Cannot open include file: 'pthread.h': No such file or directory (compiling source file C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\ExpatAdapter.cpp) [C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\exiv2-xmp.vcxproj]
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\XMPCore_Impl.hpp(29,11): fatal  error C1083: Cannot open include file: 'pthread.h': No such file or directory (compiling source file C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\XMPMeta-Parse.cpp) [C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\exiv2-xmp.vcxproj]
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\XMPCore_Impl.hpp(29,11): fatal  error C1083: Cannot open include file: 'pthread.h': No such file or directory (compiling source file C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\XMPIterator.cpp) [C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\exiv2-xmp.vcxproj]
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\XMPCore_Impl.hpp(29,11): fatal  error C1083: Cannot open include file: 'pthread.h': No such file or directory (compiling source file C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\XMPMeta.cpp) [C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\exiv2-xmp.vcxproj]
# C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\XMPCore_Impl.hpp(29,11): fatal  error C1083: Cannot open include file: 'pthread.h': No such file or directory (compiling source file C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\src\WXMPUtils.cpp) [C:\Sandbox\IPAM\DevRoot\IntermediateFiles\Debug\ThirdPartyComponents\Exiv2\xmpsdk\exiv2-xmp.vcxproj]
###  -- LGP 2022-12=07
ifeq (VisualStudio.Net,$(findstring VisualStudio.Net,$(BuildPlatform)))
CFLAGS += /DWIN32
CXXFLAGS += /DWIN32
# We link the STATIC libexpat, but exiv2 finds it via FindEXPAT/pkg-config rather than expat's
# exported cmake target, so it never picks up expat's PUBLIC -DXML_STATIC. Without this, xmp.obj
# declares the XML_* entrypoints __declspec(dllimport) and linking exiv2.exe emits a pile of
# LNK4217 "symbol defined in libexpat.lib ... is imported by" warnings.
CFLAGS += /DXML_STATIC
CXXFLAGS += /DXML_STATIC
endif


#
#PARALLEL BUILD TRICKERY
#	We CANNOT find out the argument to -j (-jN). But even if we could, we would
#	really need to shared the same job-server in any other tasks which is captured in $(JOBSERVER_INFO)
#	Really - for now - just use if {JOBSERVER_INFO} is empty or not as a flag for whether or not to do any
#	parallel build magic (windoze and unix)
#		-- LGP 2019-01-10
#

# JOBSERVER_INFO is the data to be assigned to MFLAGS in calling sub-make.
# MAYBE it should come from MAKEFLAGS? and maybe 
# NOTE: SUBTLE - YOU CANNOT read the MFLAGS variable from THIS MAKE, but must do it from a SUBSHELL
JOBSERVER_INFO=$(filter -j --jobserver-fds=% --jobserver-auth=%, $(shell echo $${MFLAGS}))

CMAKE_BUILD_EXTRAS_=
CMAKE_BUILD_EXTRAS_+= -v
ifneq ($(JOBSERVER_INFO),)
ifeq (Unix,$(BuildPlatform))
# Not perfect, but maybe OK - best if cmake supported same job-server
CMAKE_BUILD_EXTRAS_ += -j10
else ifeq (VisualStudio.Net,$(findstring VisualStudio.Net,$(BuildPlatform)))
# closest we can easily get to approximating support for job-server
export CL+=/MP
endif
endif

ifeq ($(DETECTED_HOST_OS),MSYS)
# Only needed to prevent failure with -j flag
TOOLSET_CMD_ENV_SETS_+= MAKEFLAGS= MFLAGS= CL= 
endif

doBuilds_:
	@mkdir -p $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)
	@rm -f $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/CONFIGURE-OUT.txt && touch  $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/CONFIGURE-OUT.txt
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) `$(StroikaSourceRoot)Build/Scripts/SubstituteBackVariables "Exiv2 ${VERSION} - Configuring (See $(OUTPUT_WORKDIR_PRETTYNAME)CONFIGURE-OUT.txt)"` "... "
	@echo CXX='$(CXX)' >>  $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/CONFIGURE-OUT.txt
	@echo CFLAGS='$(CFLAGS)' >>  $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/CONFIGURE-OUT.txt
	@echo CXXFLAGS='$(CXXFLAGS)' >>  $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/CONFIGURE-OUT.txt
	@echo 'cd $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_) ; $(TOOLSET_CMD_ENV_SETS_)cmake $(CMAKE_ARGS) $(CMAKE_CURRENT_SOURCE_DIR)' >> $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/CONFIGURE-OUT.txt 2>&1
	@cd $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_) ; $(TOOLSET_CMD_ENV_SETS_)cmake $(CMAKE_ARGS) $(CMAKE_CURRENT_SOURCE_DIR) >> $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/CONFIGURE-OUT.txt 2>&1
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) `$(StroikaSourceRoot)Build/Scripts/SubstituteBackVariables "Exiv2 ${VERSION} - Compiling (See $(OUTPUT_WORKDIR_PRETTYNAME)BUILD-OUT.txt)"` "... "
	@cd $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_) && $(ECHO) $(TOOLSET_CMD_ENV_SETS_)"cmake --build . --config $(CMAKE_CONFIGURATION) $(CMAKE_BUILD_EXTRAS_)" > $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/BUILD-OUT.txt 2>&1
	@cd $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_) && $(TOOLSET_CMD_ENV_SETS_)cmake --build . --config $(CMAKE_CONFIGURATION) $(CMAKE_BUILD_EXTRAS_)>> $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/BUILD-OUT.txt 2>&1
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) `$(StroikaSourceRoot)Build/Scripts/SubstituteBackVariables "Exiv2 ${VERSION} - Copying builds (See $(OUTPUT_WORKDIR_PRETTYNAME)INSTALL.OUT)"` "... "
	@#NB: Set MAKEFLAGS= to silence warnings about -j jobserver when run with -j N (probaly bug with Exiv2 3.2 cmake makefile but didnt dig cuz not important)
	@cd $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_) && $(ECHO) $(TOOLSET_CMD_ENV_SETS_)"cmake --build . --config $(CMAKE_CONFIGURATION) --target install" > $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/INSTALL.OUT
	@MAKEFLAGS= && cd $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_) && $(TOOLSET_CMD_ENV_SETS_)cmake --build . --config $(CMAKE_CONFIGURATION) --target install >> $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/INSTALL.OUT
ifeq (Unix,$(BuildPlatform))
else ifeq (VisualStudio.Net,$(findstring VisualStudio.Net,$(BuildPlatform)))
	@#We get warnings about a missing pdb file when linking otherwise...(not sure why since symbol info sb in the .lib)
	@$(ECHO) "cp $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/src/exiv2s-c.dir/$(CMAKE_CONFIGURATION)/exiv2s*.pdb ${PER_CONFIGURATION_BUILDS_DIR}lib/ 2>/dev/null || :" >> $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/INSTALL.OUT
	@cp $(PER_CONFIGURATION_THIS_INTERMEDIATEFILES_DIR_NOSLASH_)/src/exiv2s-c.dir/$(CMAKE_CONFIGURATION)/exiv2s*.pdb ${PER_CONFIGURATION_BUILDS_DIR}lib/ 2>/dev/null || :
endif



check-prerequisite-tools:
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) -n "Exiv2 ${VERSION} - Checking Prerequisite tools ... "
	@{ type cmake > /dev/null 2>&1; } || { $(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) && $(StroikaSourceRoot)Build/Scripts/GetMessageForMissingTool cmake && exit 1; }
	@$(ECHO) "done";
