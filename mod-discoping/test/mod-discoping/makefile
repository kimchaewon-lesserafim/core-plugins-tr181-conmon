include ../test_defines.mk

TARGET = run_test
TARGET_MODULE = target_module.so
SOURCES += $(wildcard ./*.c)
OBJECTS = $(addprefix $(OBJDIR)/,$(notdir $(SOURCES:.c=.o)))

WRAP_FUNC=-Wl,--wrap=
MOCK_WRAP = arp_socket_delete \
            ndp_socket_delete \
            arp_socket_new \
            arp_socket_set_userdata \
            arp_socket_send_request \
            ndp_socket_new \
            ndp_socket_set_userdata \
            ndp_socket_send_request \
            amxm_execute_function \
            amxrt_get_parser

LDFLAGS += -g $(addprefix $(WRAP_FUNC),$(MOCK_WRAP))
include ../test_targets.mk
