- [can't find so in the same directory](http://serverfault.com/questions/279068/cant-find-so-in-the-same-directory-as-the-executable/402590#402590)
- Makefile.am example
```
kenlm_home  = ${kenlm}
kenlm_inc   = ${kenlm_home}
kenlm_lib   = ${kenlm_home}/lib

AM_CPPFLAGS = -O3 -DNDEBUG -DKENLM_MAX_ORDER=6 -lrt -I${kenlm_inc}
LDFLAGS  = -Wl,-R -Wl,${kenlm_lib}  # <---- add rpath here for non-standard library kenlm
OPTS = #-DDEBUG

lib_LTLIBRARIES = libckenlm.la

libckenlm_la_SOURCES = ckenlm.cc
libckenlm_la_LDFLAGS = -avoid-version -no-undefined -L${kenlm_lib} -lkenlm
libckenlm_la_CFLAGS = -g -Wall -fPIC ${OPTS}

```