.PHONY: all clean

NAME := chapter-1-theorems

all:
	pdflatex $(NAME).tex
	pdflatex $(NAME).tex
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc

clean:
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc $(NAME).pdf
