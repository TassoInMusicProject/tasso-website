##
## Generates data/ for the cadence browser (index.md) with humlib's
## autocadence tool.
##
## make        Clone the Tasso score corpus and humlib (master branch)
##             into .cache/ at the top of the website, or pull their latest
##             changes if they are already there, build autocadence, and
##             regenerate data/.
##
## make data CORPUS=/path/to/tasso-scores AUTOCADENCE=/path/to/bin/autocadence
##             Regenerate data/ from existing checkouts, without cloning,
##             pulling or building anything.
##
## Only the clones in .cache/ are ever pulled or built.  Set OUTPUT to
## write the data somewhere other than data/, and cadence_data_url in
## _config.yml to the URL it is served from.
##

OUTPUT        ?= data
CACHE         ?= ../../.cache
CORPUS_URL    ?= https://github.com/TassoInMusicProject/tasso-scores.git
HUMLIB_URL    ?= https://github.com/craigsapp/humlib.git
HUMLIB_BRANCH ?= master

CORPUS_CACHE   = $(CACHE)/tasso-scores
HUMLIB_CACHE   = $(CACHE)/humlib

CORPUS        ?= $(CORPUS_CACHE)
AUTOCADENCE   ?= $(HUMLIB_CACHE)/bin/autocadence

.PHONY: all update corpus humlib data clean

all: update data

update: corpus humlib

corpus:
	@if [ -d "$(CORPUS_CACHE)/.git" ]; then \
		echo "Updating $(CORPUS_CACHE)"; \
		git -C "$(CORPUS_CACHE)" pull --ff-only; \
	else \
		mkdir -p "$(CACHE)" && \
		git clone --depth 1 "$(CORPUS_URL)" "$(CORPUS_CACHE)"; \
	fi

# "make library" regenerates humlib's tracked min/ files, so restore them
# before pulling.
humlib:
	@if [ -d "$(HUMLIB_CACHE)/.git" ]; then \
		echo "Updating $(HUMLIB_CACHE)"; \
		git -C "$(HUMLIB_CACHE)" checkout -- min && \
		git -C "$(HUMLIB_CACHE)" pull --ff-only; \
	else \
		mkdir -p "$(CACHE)" && \
		git clone --depth 1 --branch "$(HUMLIB_BRANCH)" "$(HUMLIB_URL)" "$(HUMLIB_CACHE)"; \
	fi
	$(MAKE) -C "$(HUMLIB_CACHE)" library
	$(MAKE) -C "$(HUMLIB_CACHE)" autocadence

data:
	bin/makeData --corpus "$(CORPUS)" --autocadence "$(AUTOCADENCE)" --output "$(OUTPUT)"

# Removes only the default output directory, never a custom OUTPUT.
clean:
	rm -rf data data.build data.old
