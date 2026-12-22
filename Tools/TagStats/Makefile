export TOP_ROOT		:=	$(abspath ../../)/
export StroikaSourceRoot	:=	$(TOP_ROOT)ThirdPartyComponents/Stroika/StroikaRoot/
SrcDir				:=	$(TOP_ROOT)Tools/TagStats/

include $(StroikaSourceRoot)Build/Lib/Make/SharedMakeVariables-Default.mk

include $(StroikaSourceRoot)Build/Lib/Make/SharedBuildRules-Default.mk

SHELL=/bin/bash


all:
	@$(StroikaSourceRoot)/Build/Scripts/CheckValidConfiguration $(CONFIGURATION)
	@$(MAKE) --directory=Sources --no-print-directory all


clean clobber::
	@$(StroikaSourceRoot)/Build/Scripts/PrintLevelLeader $(MAKE_INDENT_LEVEL) && $(ECHO) "IPAM/Tools/TagStats $(call FUNCTION_CAPITALIZE_WORD,$@) {$(CONFIGURATION)}:"
	@$(MAKE) --directory=Sources --silent $@


format-code:
	@$(StroikaSourceRoot)Build/Scripts/FormatCode Sources *.h *.inl *.cpp
