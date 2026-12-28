# Builds the report: main.tex -> ../report.pdf
# Needs latexmk (included in TeX Live and MacTeX).

MAIN     := main
BUILD    := build
OUT      := ../report.pdf
LATEXMK  := latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error -outdir=$(BUILD)

.PHONY: all watch clean distclean FORCE

all: $(OUT)

$(OUT): $(BUILD)/$(MAIN).pdf
	cp $< $@

# latexmk tracks the dependencies (figures, .bib, \input files) itself,
# so it always runs and only recompiles when something changed.
$(BUILD)/$(MAIN).pdf: FORCE
	$(LATEXMK) $(MAIN).tex

# Recompile on every save; stop with Ctrl+C.
# This updates build/main.pdf; run `make` at the end to refresh ../report.pdf.
watch:
	$(LATEXMK) -pvc $(MAIN).tex

# Remove the temporary files, keep ../report.pdf.
clean:
	rm -rf $(BUILD)

# Remove everything that was generated.
distclean: clean
	rm -f $(OUT)

FORCE: