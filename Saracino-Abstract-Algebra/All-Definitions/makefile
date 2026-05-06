.PHONY: all clean

NAME := definitions-master
HERE := All-Definitions

all: ../master.aux
	cd .. && pdflatex --output-directory=$(HERE) $(HERE)/$(NAME).tex
	cd .. && pdflatex --output-directory=$(HERE) $(HERE)/$(NAME).tex
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc

../master.aux:
	$(MAKE) -C .. master

clean:
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc $(NAME).pdf
