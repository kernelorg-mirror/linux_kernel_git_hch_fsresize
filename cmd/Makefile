
CFLAGS+= -I../include -Wall -O2

OBJS= cmd.o \
	../gnulib/xmalloc.o ../gnulib/xalloc-die.o ../gnulib/basename-lgpl.o \
	../gnulib/exitfail.o ../gnulib/xstrtoll.o ../gnulib/closeout.o \
	../gnulib/close-stream.o ../gnulib/progname.o ../gnulib/version-etc.o \
	../gnulib/version-etc-fsf.o ../gnulib/argmatch.o \
	../gnulib/quote.o ../gnulib/quotearg.o

fsresize: $(OBJS)
	$(CC) -o fsresize $(OBJS) -lncurses -lreadline -luuid ../libparted/libparted.a 

all: fsresize

clean:
	rm -f $(OBJS) parted-fs
