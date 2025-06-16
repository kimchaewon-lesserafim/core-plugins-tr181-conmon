include ../test_defines.mk

TARGET = run_test
SOURCES += $(wildcard ./*.c)
OBJECTS = $(addprefix $(OBJDIR)/,$(notdir $(SOURCES:.c=.o)))


WRAP_FUNC=-Wl,--wrap=
MOCK_WRAP=netmodel_openQuery_luckyIntf \
          netmodel_openQuery_isUp \
          netmodel_openQuery_getDHCPOption \
          netmodel_openQuery_getFirstParameter \
          netmodel_openQuery_hasFlag \
          netmodel_openQuery_luckyAddrAddress \
          netmodel_getFirstParameter \
          netmodel_luckyAddrAddress \
          netmodel_cleanup \
          netmodel_initialize \
          netmodel_closeQuery \
          amxm_execute_function \
          amxrt_get_parser \
          amxm_so_open \
          amxrt_get_dm

LDFLAGS += -g $(addprefix $(WRAP_FUNC),$(MOCK_WRAP))

include ../test_targets.mk
