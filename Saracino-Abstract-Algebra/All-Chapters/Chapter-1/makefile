.PHONY: all clean kinds standalone

NAME := chapter-1
KINDS := Chapter-1-Definitions Chapter-1-Theorems Chapter-1-Exercises

all: standalone kinds

standalone:
	pdflatex $(NAME).tex
	pdflatex $(NAME).tex
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc

kinds:
	@for k in $(KINDS); do $(MAKE) -C $$k; done

clean:
	@rm -f $(NAME).aux $(NAME).log $(NAME).out $(NAME).toc $(NAME).pdf
	@for k in $(KINDS); do $(MAKE) -C $$k clean; done
