- [cre2](https://github.com/marcomaggi/cre2)
- [cre2 manual](http://marcomaggi.github.io/docs/cre2.html)
- example code
```c

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <cre2.h>

cre2_regexp_t*   rex;
cre2_options_t*  opt;
const char*      pattern;

// 1. build regular expression
pattern = "다음";
opt     = cre2_opt_new();
cre2_opt_set_posix_syntax(opt, 1);
rex = cre2_new(pattern, strlen(pattern), opt);
if (cre2_error_code(rex)) { 
  // do error handling
}

// 2. match regular expression
cre2_string_t   match;
int         nmatch = 1;
int         e;
const char *    text = "다음검색";
int         text_len = strlen(text);

e = cre2_match(rex, text, text_len, 0, text_len, CRE2_UNANCHORED, &match, nmatch);
if (e != 1) {
  // do error handling
}
printf("match: retval=%d\n, ", e);
printf("%s\t%d\n", match.data, match.length);

// 3. delete regular expression
cre2_delete(rex);
cre2_opt_delete(opt);


```