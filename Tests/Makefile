export TOP_ROOT:=$(shell realpath ../)/
export StroikaSourceRoot:=$(TOP_ROOT)ThirdPartyComponents/Stroika/StroikaRoot/

include $(StroikaSourceRoot)Build/Lib/Make/SharedMakeVariables-Default.mk

Tests	:=	Geolocation ImportMetadataTool Metadata

all clean clobber format-code:
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) "Tests $(call FUNCTION_CAPITALIZE_WORD,$@) {$(CONFIGURATION)}:"
	@for t in $(Tests); do\
		$(MAKE) --directory=$$t --no-print-directory MAKE_INDENT_LEVEL=$$(($(MAKE_INDENT_LEVEL)+1)) $@ || exit $$?;\
	done

# runs every test, even after one fails, and fails if any did
run-tests:
	@$(StroikaSourceRoot)Build/Scripts/CheckValidConfiguration $(CONFIGURATION)
	@$(StroikaSourceRoot)Build/Scripts/PrintProgressLine $(MAKE_INDENT_LEVEL) "Tests Run {$(CONFIGURATION)}:"
	@failed=0;\
	for t in $(Tests); do\
		$(StroikaBuildsRoot)$(CONFIGURATION)/IPAM/Tests/$$t/$$t$(EXE_SUFFIX) || failed=1;\
	done;\
	exit $$failed
