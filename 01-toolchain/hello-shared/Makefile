CROSS_COMPILE ?= aarch64-linux-gnu-
CC     = $(CROSS_COMPILE)gcc
CFLAGS ?= -Wall -Wextra -O2

all: hello libmessage.so

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

libmessage.so: message.o
	$(CC) -shared -Wl,-soname,libmessage.so -o $@ message.o

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

hello: main.o libmessage.so
	$(CC) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f hello libmessage.so *.o

.PHONY: all clean
