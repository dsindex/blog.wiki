- [cre2](https://github.com/marcomaggi/cre2)
- [cre2 manual](http://marcomaggi.github.io/docs/cre2.html)
- example code
```c

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <cre2.h>

cre2_regexp_t* build_cre2(const char* pattern)
{
    cre2_regexp_t*  rex;
    cre2_options_t* opt;
    int e;
    if( pattern == NULL || *pattern == '\0' ) return NULL;
    opt = cre2_opt_new();
    if( !opt ) return NULL;
    cre2_opt_set_posix_syntax(opt, 1);
    cre2_opt_set_perl_classes(opt, 1);
    cre2_opt_set_longest_match(opt, 1);
    rex = cre2_new(pattern, strlen(pattern), opt);
    if( !rex ) {
        cre2_opt_delete(opt);
        return NULL;
    }
    e = cre2_error_code(rex);
    if( e ) {
        fprintf(stderr,"error code = %d\n", e);
        cre2_delete(rex);
        cre2_opt_delete(opt);
        return NULL;
    }
    cre2_opt_delete(opt);
    return rex;
}

void destroy_cre2(cre2_regexp_t* rex)
{
    cre2_delete(rex);
}

const char* match_cre2(cre2_regexp_t* rex, const char* text, int* begin, int* len)
{
    cre2_string_t   input = { .data = text, .length = strlen(text)+1 };
    int             nmatch  = 1;
    cre2_string_t   strings[nmatch];
    cre2_range_t    ranges[nmatch];
    int             e;

    fprintf(stdout, "input.data = %s\n", input.data);

    e = cre2_find_and_consume_re(rex, &input, strings, nmatch);
    if( e != 1 ) return NULL;

    cre2_strings_to_ranges(text, ranges, strings, nmatch);

    *begin = ranges[0].start;
    *len   = ranges[0].past - ranges[0].start;
    return input.data;
}

int main (int argc, const char *const argv[])
{
    cre2_regexp_t*  rex;
    cre2_options_t* opt;
    const char*     pattern;
    const char*     text;
    const char*     p;
    int             begin;
    int             len;

    pattern = "(다음|다음검색)";
    rex = build_cre2(pattern);
    if( !rex ) return 1;

    text = "...다음검색을하다다음에";
    p = match_cre2(rex, text, &begin, &len);
    while( p ) {
        fprintf(stdout, "begin = %d\n", begin);
        fprintf(stdout, "len = %d\n", len);
        p = match_cre2(rex, p, &begin, &len);
    }

    destroy_cre2(rex);

}

```