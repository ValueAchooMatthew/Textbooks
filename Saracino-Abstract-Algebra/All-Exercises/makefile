.PHONY: all clean

NAME := exercises-master
HERE := All-Exercises

all: ../master.aux
	cd .. && pdflatex --output-directory=$(HERE) $(HERE)/$(NAME).tex
	cd .. && pdflatex --output-directory=$(HERE) $(HERE)/$(NAME).tex
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc

../master.aux:
	$(MAKE) -C .. master

clean:
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc $(NAME).pdf
