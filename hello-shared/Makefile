# Cross-compile an executable and its shared library.
# Select the toolchain with e.g.  export CROSS_COMPILE=aarch64-linux-gnu-
CROSS_COMPILE ?= aarch64-linux-gnu-
CC := $(CROSS_COMPILE)gcc

CFLAGS  ?= -Wall -Wextra -O2
# -MMD -MP: generate .d files so objects rebuild when headers change
DEPFLAGS = -MMD -MP

# $$ORIGIN: the loader looks in the directory containing the executable.
# Make turns $$ into $; the single quotes keep the shell from expanding it.
LDFLAGS_APP = -L. -Wl,-rpath,'$$ORIGIN'

all: hello libmessage.so

# -fPIC: position-independent code, required so the library can be mapped
# at any address and its code pages shared between processes.
message.o: message.c message.h
	$(CC) $(CFLAGS) $(DEPFLAGS) -fPIC -c $< -o $@

main.o: main.c message.h
	$(CC) $(CFLAGS) $(DEPFLAGS) -c $< -o $@

libmessage.so: message.o
	$(CC) -shared -o $@ $<

hello: main.o libmessage.so
	$(CC) -o $@ main.o $(LDFLAGS_APP) -lmessage

clean:
	rm -f hello libmessage.so main.o message.o main.d message.d

-include main.d message.d

.PHONY: all clean
