SUBDIRS = src

dist_man_MANS = rdate.1

EXTRA_DIST = \
	autogen.sh \
	rdate.spec \
	README.md \
	NEWS.md


# README and NEWS are generated from their Markdown sources
README: README.md
	$(AM_V_GEN)cat $(srcdir)/README.md > $@

NEWS: NEWS.md
	$(AM_V_GEN)cat $(srcdir)/NEWS.md > $@

# ChangeLog is generated from the git history, when there is one
.PHONY: ChangeLog
ChangeLog:
	$(AM_V_GEN)if test -e "$(top_srcdir)/.git"; then \
	  git -C "$(top_srcdir)" log --oneline > $@.tmp && mv -f $@.tmp $@; \
	elif test ! -f "$(srcdir)/ChangeLog"; then \
	  echo "See $(PACKAGE_URL)/commits" > $@; \
	fi
