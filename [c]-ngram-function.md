- generate ngrams(minsize=3, maxsize=6) from a given word(utf-8)

- code snippet from [fasttext](https://github.com/facebookresearch/fastText)
```c++
#include <iostream>
#include <string>
#include <vector>

static uint32_t hash(const std::string& str) {
    uint32_t h = 2166136261;
    for (size_t i = 0; i < str.size(); i++) {
        h = h ^ uint32_t(str[i]);
        h = h * 16777619;
    }
    return h;
}

int main(int argc, char** argv) {
    std::string word = "다음abc검색";
    std::vector<int32_t> ngrams;
    int32_t nwords_ = 0;

    for (size_t i = 0; i < word.size(); i++) {
        std::string ngram;
        if ((word[i] & 0xC0) == 0x80) continue;
        for (size_t j = i, n = 1; j < word.size() && n <= 6; n++) {
            ngram.push_back(word[j++]);
            while (j < word.size() && (word[j] & 0xC0) == 0x80) {
                ngram.push_back(word[j++]);
            }
            if (n >= 3 && !(n == 1 && (i == 0 || j == word.size()))) {
                int32_t h = hash(ngram) % 2000000;
                ngrams.push_back(nwords_ + h);
                std::cout << ngram << "\t" << h << std::endl;
            }
        }
    }
    return 0;
}

$ g++ -g t.cc -std=c++0x -o t
$ ./t
다음a	1654113
다음ab	1531961
다음abc	324142
다음abc검	1639534
음ab	1312073
음abc	1585822
음abc검	1507422
음abc검색	1500818
abc	920331
abc검	1809385
abc검색	778471
bc검	572426
bc검색	133630
c검색	676766

```