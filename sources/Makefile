 # Directory for `make install` (executable)
BINDIR ?= /usr/bin

# Directory for the data files (books, personalities).
# Empty by default: no system path is built into the executable, which then looks
# for its data next to itself, or in $RODENT4HOME if that variable is set.
# For an installed version: make DATADIR=/usr/share/rodentIV && make DATADIR=/usr/share/rodentIV install
DATADIR ?=
DATAFLAG = $(if $(DATADIR),-DRODENT_DATADIR=$(DATADIR))

# define the C compiler to use
CC = g++

# define the compile-time flags
CFLAGS = -g -w -Wfatal-errors -pipe -DNDEBUG -O3 -fno-rtti -finline-functions -fprefetch-loop-arrays $(DATAFLAG)
C1FLAGS = -g -w -Wfatal-errors -pipe -DWRITEDEBUGFILE $(DATAFLAG)

# define the link options
LDFLAGS = -s -lm
LD1FLAGS = -lm

# define output name and settings file
EXENAME= ../exe/rodentIV

default: build

build:
	@echo "Type make help for additional options"
	$(CC) $(LDFLAGS) $(CFLAGS) -std=c++14 src/*.cpp -o $(EXENAME)

clean:
	rm -f $(EXENAME)

install:
	@test -n "$(DATADIR)" || { echo "Set DATADIR, e.g. make DATADIR=/usr/share/rodentIV install"; exit 1; }
	mkdir -p -m 755 $(BINDIR)
	mkdir -p -m 755 $(DATADIR)
	cp $(EXENAME) $(BINDIR)
	find -name '*.txt' -type f -exec cp '{}' $(DATADIR) \;
	cp -r ../books $(DATADIR)
	cp -r ../personalities $(DATADIR)
	chmod 755 $(BINDIR)/$(notdir $(EXENAME))
	find $(DATADIR) -type d -exec chmod 755 {} +
	find $(DATADIR) -type f -exec chmod 644 {} +

help:
	@echo ""
	@echo "To compile RodentIV type:"
	@echo ""
	@echo "make build		> Compile Rodent IV"
	@echo "make install		> Install Rodent IV (root privileges required)"