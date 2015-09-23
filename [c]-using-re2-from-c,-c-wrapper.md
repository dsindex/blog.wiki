- [cre2](https://github.com/marcomaggi/cre2)
- [cre2 manual](http://marcomaggi.github.io/docs/cre2.html)
- example code
```c

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/time.h>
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

char* match_cre2(cre2_regexp_t* rex, char* text, int* begin, int* len)
{
    cre2_string_t   input = { .data = text, .length = strlen(text)+1 };
    int             nmatch  = 1;
    cre2_string_t   strings[nmatch];
    cre2_range_t    ranges[nmatch];
    int             e;

    e = cre2_find_and_consume_re(rex, &input, strings, nmatch);
    if( e != 1 ) return NULL;

    cre2_strings_to_ranges(text, ranges, strings, nmatch);

    *begin = ranges[0].start;
    *len   = ranges[0].past - ranges[0].start;
    return (char*)input.data;
}

char* read_regs(char* regs_file)
{
    int             size;
    char            string[DTRIE_VAL_SIZE+1];
    int             cnt_line;
    FILE*           fp;
    char*           pattern;
    int             capa = DTRIE_VAL_SIZE;
    int             limit = DTRIE_VAL_SIZE;
    char*           realloc_ptr;

    fp = fopen(regs_file, "r");
    if( !fp ) {
        fprintf(stderr,"file open error : %s\n", regs_file);
        return NULL;
    }
    pattern = malloc(sizeof(char)*DTRIE_VAL_SIZE+10);
    if( !pattern ) {
        fprintf(stderr,"malloc fail\n");
        return NULL;
    }

    strcat(pattern, "(");

    cnt_line = 0;
    while(fgets(string, DTRIE_VAL_SIZE, fp) != NULL) {
        size = strlen(string);
        if(string[size-1] == '\n'){
            string[size-1] = '\0';
            --size;
        }
        if(size > 1 && string[size-1] == '\r'){
            string[size-1] = '\0';
            --size;
        }
        if(string[0] == '\0')
            continue;

        // re-sizing
        if( limit - size <= 10 ) {
            capa = capa * 2;
            limit = capa + limit;
            realloc_ptr = realloc(pattern, capa * 2);
            if( !realloc_ptr ) {
                fprintf(stderr,"realloc fail\n");
                return NULL;
            }
            pattern = realloc_ptr;
        }

        if(cnt_line==0) {
            strcat(pattern, string);
            limit -= strlen(string);
        } else {
            strcat(pattern, "|");
            limit -= 1;
            strcat(pattern, string);
            limit -= strlen(string);
        }

        cnt_line++;
    }

    strcat(pattern, ")");

    fclose(fp);
    return pattern;

}

int main(int    argc, char  *argv[])
{
    int             size;
    char            string[LINE_SIZE+1];
    int             cnt_line;

    cre2_regexp_t*  rex;
    char*           pattern;
    char*           p;
    int             begin;
    int             len;
    char            chr;
    int             base;

    struct timeval t1,t2;

    if(argc != 2) {
        fprintf(stderr,"%s <regs_file>\n",argv[0]);
        exit(1);
    }

    pattern = read_regs(argv[1]);
    if( !pattern ) return 1;

    fprintf(stderr, "pattern = %s\n", pattern);

    rex = build_cre2(pattern);
    if( !rex ) return 1;

    gettimeofday(&t1, NULL);

    cnt_line = 0;
    while(fgets(string, LINE_SIZE, stdin) != NULL) {
        size = strlen(string);
        if(string[size-1] == '\n'){
            string[size-1] = '\0';
            --size;
        }
        if(size > 1 && string[size-1] == '\r'){
            string[size-1] = '\0';
            --size;
        }
        if(string[0] == '\0')
            continue;

        p = string;
        base = 0;
        p = match_cre2(rex, p, &begin, &len);
        while( p ) {
            fprintf(stdout, "%d\t", base+begin);
            fprintf(stdout, "%d\t", len);
            chr = *(string+base+begin+len);
            *(string+base+begin+len) = '\0';
            fprintf(stdout, "%s\n", string+base+begin);
            *(string+base+begin+len) = chr;

            base += begin + len;
            p = match_cre2(rex, p, &begin, &len);
        }

        cnt_line++;
    }

    gettimeofday(&t2, NULL);
    fprintf(stderr,"elapsed time = %lf sec\n",((t2.tv_sec - t1.tv_sec)*1000000 + t2.tv_usec - t1.tv_usec)/(double)1000000);

    destroy_cre2(rex);
    if( pattern ) free(pattern);

    return 0;

}

[regular expressions file]
\d+개월
\d+명
\d+일
[월년]{0,1}\s*\d+만[원명]{0,1}
\d+억[원]{0,1}
\d+년[간]{0,1}
\d+년[도]{0,1}
\d+\s*/\s*\d+\s*/\s*d+
분당\s*\d+\s*-\s*\d+발
\d+[.]{0,1}\d*kg\s*[~-]\d+[.]{0,1}\d*kg
밤\s*\d+\s*~\s*새벽\s*\d+시
만\s*\d+세
utc\s*-\s*\d[\d:]*

....

```
- be carefull using '.+' operator in regular expressions
  - because re2 uses NFA(simulate possible path and merge strategy), '.+' operator makes it too slow.
  - use '.{0,n}' instead.