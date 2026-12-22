export TOP_ROOT:=$(abspath ../../)/
StroikaSourceRoot	:=	$(TOP_ROOT)ThirdPartyComponents/Stroika/StroikaRoot/
SrcDir		:=	$(TOP_ROOT)LibIPAM/

include $(StroikaSourceRoot)Build/Lib/Make/SharedMakeVariables-Default.mk

ObjDir		:=	$(StroikaIntermediateFilesRoot)$(CONFIGURATION)/IPAM/LibIPAM/Common/

include $(StroikaSourceRoot)Build/Lib/Make/SharedBuildRules-Default.mk



SubDirs:=\


Objs	:=	\
	$(ObjDir)Geolocation${OBJ_SUFFIX}\


all:	
	mkdir -p $(ObjDir)
	$(MAKE) -s $(Objs)


Objs += $(SUBDIR_OBJS)


clean::
	@rm -f $(SUBDIR_OBJS)
