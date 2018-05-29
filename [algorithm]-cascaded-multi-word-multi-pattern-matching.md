- n개의 패턴이 있음
```
예)
a b c
x y
b c d e
e f
```

- 순서를 유지하면서 불연속적인 패턴매칭이 필요한 경우, 어떤 알고리즘을 사용해야 효율적인지?
```
예) 
in = 'axybzcode'
match = 'abc', 'xy', 'bcde'
```

- 모든 패턴에 대해서 최대 길이(토큰 단위)를 m이라고 하자. m개의 column을 생성한다. 
```
예)
column-0
a
x
b
e

column-1
b
y
c
f

column-2
c
d

column-3
e
```

- 또한, 원본 패턴 파일을 만든다.
```
예)
a b c
x y
b c d e
e f
```

- 생성된 모든 column에 대해 AC(Aho-Corasick)를 빌드하고, 원본 패턴 파일도 TRIE로 만든다. 원본 패턴이 필요한 이유는 matching 결과를 validation하기 위해서임.

- code snippet
```c++
...

static void push_buffer(char* buf, int* limit, char* token)
{
    char*       p;
    p = buf;
    if( buf[0] != '\0' ) {
        p = xstrlcat(p, " ", limit);
    }
    p = xstrlcat(p, token, limit);
}

static void pop_buffer(char* buf, int* limit)
{
    char*       p;
    int         before;
    int         after;

    /*
     * buf   : a b c
     * limit : 100
     * ->
     * buf   : a b
     * limit : 102
     *
     */
    before = strlen(buf);
    p = strrchr(buf, ' ');
    if( p ) {
        *p = '\0';
        after = strlen(buf);
        *limit = *limit + (before - after);
    } else {
        buf[0] = '\0';
        *limit = BUFFER_SIZE_MAX;
    }
}

static int is_valid_boundary(char* string, int bpos, int epos)
{
    ...
}

static int filter_func(ac_obj_t** filter_ac,
                       int column,
                       trie_obj_t* filter_trie,
                       char* string,
                       char* buf,
                       int* limit)
{
    ...
    // condition for termination
    strval = check_trie(filter_trie, buf);
    if( strval ) {
        debug(
            fprintf(stdout, "[FILTER TRIE MATCH]\t%d,%s,%s\n", column, buf, strval);
        );
        return 1;
    }

    if( column >= MAX_COLUMN ) return 0;
    ac = filter_ac[column];
    num = ac_search(ac, string, &val);
    if( num != 0 ) {
        for( i=0; i<num; i++ ) {
            if(val != NULL) {
                ...
                if( !is_valid_boundary(string, bpos, epos) ) {
                    profile(
                        fprintf(stdout, "[BOUNDARY]\t%s\t%d\t%d\t%s\t%s\n", string, bpos, epos, val->key->data, &string[bpos]);
                    );
                    val = val->next;
                    continue;
                }
                push_buffer(buf, limit, (char*)ac_data_key->data);
                debug(
                    fprintf(stdout, "[FILTER AC(%d) MATCH]\t%d/%d\t%d,%d,%s,%s,%s\n", column, i, num-1, bpos, epos, val->key->data, val->val->data, buf);
                );
                ret = filter_func(filter_ac, column+1, filter_trie, &string[epos], buf, limit);
                // termination
                if( ret ) {
                    ac_val_clear(val);
                    return 1;
                }
                pop_buffer(buf, limit);
            }
            val = val->next;
        }
    }
    ac_val_clear(val);
    return 0;
}

int filter(res_t* res, char* string)
{
    char            buf[BUFFER_SIZE_MAX+1];
    int             limit = BUFFER_SIZE_MAX;
    int             ret;

    if( string == NULL || *string == '\0' ) return 0;

    buf[0] = '\0';
    ret = filter_func(res->filter_ac, 0, res->filter_trie, string, buf, &limit);
    return ret;
}

```

- 위 코드에서는 해당 패턴이 하나라도 매칭되면 리턴되도록 해서, filter로 활용하고 있음