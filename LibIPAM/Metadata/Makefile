export TOP_ROOT:=$(abspath ../../)/
StroikaSourceRoot	:=	$(TOP_ROOT)ThirdPartyComponents/Stroika/StroikaRoot/
SrcDir		:=	$(TOP_ROOT)LibIPAM/

include $(StroikaSourceRoot)Build/Lib/Make/SharedMakeVariables-Default.mk

ObjDir		:=	$(StroikaIntermediateFilesRoot)$(CONFIGURATION)/IPAM/LibIPAM/Metadata/

include $(StroikaSourceRoot)Build/Lib/Make/SharedBuildRules-Default.mk

# CXXFLAGS += -I"$(call FUNCTION_CONVERT_FILEPATH_TO_COMPILER_NATIVE,$(StroikaIntermediateFilesRoot)$(CONFIGURATION)/API-Server/)"



SubDirs:=\


Objs	:=	\
	$(ObjDir)Document${OBJ_SUFFIX}\


all:	
	mkdir -p $(ObjDir)
	$(MAKE) -s $(Objs)


Objs += $(SUBDIR_OBJS)


clean::
	@rm -f $(SUBDIR_OBJS)
