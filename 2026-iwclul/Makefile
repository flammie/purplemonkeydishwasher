
LATEX=lualatex
BIBTEX=bibtex
AUTHOR=Pirinen
AUTHOR2=Wiechetek
YEAR=2026
CONFERENCE=iwclul
LATEXML=latexml
LATEXMLPOST=latexmlpost
SED=sed
LATEX2MARKDOWN=latex2markdown

.PHONY: all

PREFIX=$(AUTHOR)-$(YEAR)-$(CONFERENCE)
PREFIX2=$(AUTHOR2)-$(YEAR)-$(CONFERENCE)
PAPER=$(PREFIX).pdf
ONLINE=$(PREFIX).markdown
PAPER2=$(PREFIX2).pdf
ONLINE2=$(PREFIX2).markdown§
BEAMER=$(PREFIX)-beamer.pdf
POSTER=$(PREFIX)-poster.pdf
BOASTER=$(PREFIX)-beamer-boaster.pdf
## bibtexes cannot always handle hyphens
BIB=$(CONFERENCE)$(YEAR).bib

all: $(PAPER) $(ONLINE) $(BEAMER) $(BOASTER)

$(BOASTER): $(POSTER)

%.pdf: %.tex $(BIB)
	-$(LATEX) $<
	-$(BIBTEX) $*
	$(LATEX) $<
	$(LATEX) $<
	$(LATEX) $<

clean:
	-rm -f *.log *.bbl *.aux $(PAPER) $(BEAMER) $(BOASTER)

%.html: %.tex
	$(LATEXML) --inputencoding=utf-8 $< | $(LATEXMLPOST) --dest=$@ -
	$(SED) -i -e 's:"LaTeXML.css":"../latexml/LaTeXML.css":'\
		-e 's:"ltx-article.css":"../latexml/ltx-article.css":' $@

%.markdown: %.tex
	$(LATEX2MARKDOWN) -i $< -o $@
