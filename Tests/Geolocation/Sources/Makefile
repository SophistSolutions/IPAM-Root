export TOP_ROOT=$(abspath ../../../)/
StroikaSourceRoot	:=	$(TOP_ROOT)ThirdPartyComponents/Stroika/StroikaRoot/
SrcDir		:=	$(TOP_ROOT)Tests/Geolocation/Sources/

include $(StroikaSourceRoot)Build/Lib/Make/SharedMakeVariables-Default.mk

ObjDir		:=	$(StroikaIntermediateFilesRoot)$(CONFIGURATION)/IPAM/Tests/Geolocation/

include $(StroikaSourceRoot)Build/Lib/Make/SharedBuildRules-Default.mk

CXXFLAGS += -I"$(call FUNCTION_CONVERT_FILEPATH_TO_COMPILER_NATIVE,$(StroikaIntermediateFilesRoot)$(CONFIGURATION)/IPAM/Tests/Geolocation/)"


CXXFLAGS += -I"$(call FUNCTION_CONVERT_FILEPATH_TO_COMPILER_NATIVE,$(TOP_ROOT))"
LDFLAGS=

TARGETEXEDir			=	$(StroikaBuildsRoot)$(CONFIGURATION)/IPAM/Tests/Geolocation/
TARGETEXE				=	$(TARGETEXEDir)Geolocation${EXE_SUFFIX}

SubDirs=\



SUBDIR_OBJS := $(foreach dir, $(SubDirs), $(shell $(MAKE) CONFIGURATION=$(CONFIGURATION) --directory $(dir) -s list-objs))


Objs	=	\
	$(ObjDir)Main${OBJ_SUFFIX}\

VERSION_FILE_IN=$(TOP_ROOT)APP_VERSION
VERSION_FILE_OUT=$(StroikaIntermediateFilesRoot)$(CONFIGURATION)/IPAM/Tests/Geolocation/AppVersion.h
$(VERSION_FILE_OUT):	$(VERSION_FILE_IN)
	@mkdir -p $(StroikaIntermediateFilesRoot)$(CONFIGURATION)/IPAM/Tests/Geolocation
	@$(StroikaSourceRoot)Build/Scripts/MakeVersionFile $(VERSION_FILE_IN) $(VERSION_FILE_OUT) AppCPlusPlusVersion kAppVersion

$(ObjDir)Main${OBJ_SUFFIX} $(ObjDir)Service${OBJ_SUFFIX}:		$(VERSION_FILE_OUT)


all:
	@$(StroikaSourceRoot)/Build/Scripts/PrintLevelLeader $(MAKE_INDENT_LEVEL) && $(ECHO) "Building IPAM/Tests/Geolocation"
	@mkdir -p $(TARGETEXEDir)
	@$(MAKE) --silent $(VERSION_FILE_OUT) MAKE_INDENT_LEVEL=$$(($(MAKE_INDENT_LEVEL)+1))
	@for s in ${SubDirs}; do $(MAKE) --directory $${s} -s MAKE_INDENT_LEVEL=$$(($(MAKE_INDENT_LEVEL)+1)) all; done
	@$(MAKE) --silent $(TARGETEXE) MAKE_INDENT_LEVEL=$$(($(MAKE_INDENT_LEVEL)+1))


Objs += $(SUBDIR_OBJS)

$(TARGETEXE):	$(Objs) $(StroikaLibs) $(StroikaBuildsRoot)$(CONFIGURATION)/libIPAM$(LIB_SUFFIX)
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) "Linking `$(StroikaSourceRoot)Build/Scripts/SubstituteBackVariables $@`" "... "
	@if [ $(ECHO_BUILD_LINES) -eq 1 ]; then\
	    $(StroikaSourceRoot)Build/Scripts/PrintProgressLine $$(($(MAKE_INDENT_LEVEL)+1)) '$(call DEFAULT_LINK_LINE,$@,libIPAM,,${LDFLAGS})';\
	fi
	@$(call DEFAULT_LINK_LINE,$@,libIPAM,,${LDFLAGS})


clean::
	@rm -f $(SUBDIR_OBJS)
