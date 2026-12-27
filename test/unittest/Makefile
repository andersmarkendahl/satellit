CFLAGS = -Wall -pedantic -Werror -g
LFLAGS = `sdl2-config --libs` -lSDL2_image -lSDL2_ttf -lm -lconfig -lcunit

UNAME := $(shell uname)
ifeq ($(UNAME), Darwin)
BREW_PREFIX := $(shell brew --prefix 2>/dev/null || echo /usr/local)
CFLAGS += -I$(BREW_PREFIX)/include
LFLAGS += -L$(BREW_PREFIX)/lib
endif
PROG = utest
PROG_TARGET = $(addprefix $(SAT_GIT)/, $(PROG))
CXX = gcc
MD := mkdir

TDIR = $(SAT_WS)/unittest
INCLUDES = -I. $(addprefix -I$(SAT_GIT)/src/,generic graphics logic objects controls audio main)
vpath %.c $(SAT_GIT)/src/logic $(SAT_GIT)/src/objects
SOURCES = $(wildcard *.c) collision.c rocket.c
OBJS = $(addprefix $(TDIR)/, $(SOURCES:.c=.o))

ifdef DEBUG
CFLAGS  += -DDEBUG
endif

# top-level rule to create the program.
all: $(TDIR) $(PROG)

$(TDIR):
	$(MD) -p $(TDIR)

# Compiling
$(OBJS): $(TDIR)/%.o: %.c
	$(CXX) -c $(INCLUDES) $(CFLAGS) $< -o $@

# Linking the program.
$(PROG): $(OBJS)
	$(CXX) $(OBJS) -o $(PROG_TARGET) $(LFLAGS)

# cleaning everything that can be automatically recreated with "make".
clean:
	rm -f $(OBJS) $(PROG_TARGET)

