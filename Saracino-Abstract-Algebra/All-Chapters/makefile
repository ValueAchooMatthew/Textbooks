.PHONY: all clean

CHAPTERS := $(shell ls -d Chapter-*/ 2>/dev/null | sort -V | sed 's|/$$||')

all:
	@for c in $(CHAPTERS); do $(MAKE) -C $$c; done

clean:
	@for c in $(CHAPTERS); do $(MAKE) -C $$c clean; done
