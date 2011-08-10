
CFLAGS+= -I../include -Wall -O2

OBJS= exception.o unit.o libparted.o debug.o device.o timer.o disk.o architecture.o \
	filesys.o linux.o

OBJS+= cs/constraint.o cs/geom.o cs/natmath.o

OBJS+= fs/hfs/advfs.o fs/hfs/cache.o fs/hfs/file_plus.o fs/hfs/journal.o \
	fs/hfs/reloc.o fs/hfs/advfs_plus.o fs/hfs/file.o fs/hfs/hfs.o \
	fs/hfs/probe.o fs/hfs/reloc_plus.o

OBJS+= fs/fat/bootsector.o fs/fat/calc.o fs/fat/clstdup.o fs/fat/context.o \
	fs/fat/count.o fs/fat/fat.o fs/fat/fatio.o fs/fat/resize.o \
	fs/fat/table.o fs/fat/traverse.o

libparted.a: $(OBJS)
	$(LD) -r -o libparted.a $(OBJS)

clean:
	rm -f $(OBJS) libparted.a
