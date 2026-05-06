.PHONY: all clean

NAME := theorems-master
HERE := All-Theorems

all: ../master.aux
	cd .. && pdflatex --output-directory=$(HERE) $(HERE)/$(NAME).tex
	cd .. && pdflatex --output-directory=$(HERE) $(HERE)/$(NAME).tex
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc

../master.aux:
	$(MAKE) -C .. master

clean:
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc $(NAME).pdf
