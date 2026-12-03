CC      = gcc
CFLAGS  = -Wall -Wextra -O2 -std=c11
SRC_DIR = src
TARGETS = tcpserver tcpclient udpserver udpclient

all: $(TARGETS)

tcpserver: $(SRC_DIR)/tcpserver.c
	$(CC) $(CFLAGS) -o $@ $<

tcpclient: $(SRC_DIR)/tcpclient.c
	$(CC) $(CFLAGS) -o $@ $<

udpserver: $(SRC_DIR)/udpserver.c
	$(CC) $(CFLAGS) -o $@ $<

udpclient: $(SRC_DIR)/udpclient.c
	$(CC) $(CFLAGS) -o $@ $<

clean:
	rm -f $(TARGETS)

.PHONY: all clean
