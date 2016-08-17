- [animation](http://whocouldthat.be/visualizing-string-matching/)
- KMP algorithm
```
text      : abcabcabcabda
pattern   : abcabd
shift          abcabd               
compare          |
   
1) 'c'에서 mismatch
2) 'c'를 제외하고, substring 'abcab'에서 prefix == suffix 조건을 만족하는 것을 찾으면 'ab'
3) suffix의 해당 'ab' position으로 shift
4) 'c' 포지션에서 다시 comparison 진행

핵심 아이디어는,  
"mismatch 앞 부분 문자열의 prefix와 suffix가 같은 경우, suffix의 앞쪽에서는 절대로 pattern matching이 발생할 수 없다" 

당연하겠지만, pattern이 매칭되려면 가장 앞 문자부터 매칭되어야한다. 
따라서, mismatch되기 전까지의 substring에서 가장 앞 문자로 시작되는 것이 있으면 거기서 다시 
pattern 매칭을 시작할수 있을 것이다. 
그런데, 가장 앞 문자 하나만 고려하지 않고, 가장 앞 두문자를 고려한다면 어떨까? 
가장 앞 세문자를 고려한다면? 
이런 컨셉은 mismatch 앞 부분 문자열의 prefix와 suffix가 같은 최장 길이를 통해서 구현되는 것이다. 

animation을 보면 알겠지만, 패턴 'abcabd'에 대해서 미리 'fail value'를 계산해둔다. 

0  a  -1   <- 여기서 실패하면 0 - (-1) 점프
1  b  0    <- 여기서 실패하면 1 - 0 점프
2  c  0    <- 여기서 실패하면 2 - 0 점프
3  a  0    <- 여기서 실패하면 3 - 0 점프
4  b  1    <- 여기서 실패하면 4 - 1 점프
5  d  2    <- 여기서 실패하면 5 - 2 점프

fail value 혹은 failure function을 계산하는 방법은 아래 그림에 있는 알고리즘에 잘 설명되어 있다. 
기본 아이디어는 두개의 i, j index를 가지고 시작하는데,
pattern : abcabd
F[0]=-1, i <- 1, j <- 0
최초 'ab'에 대해서 체크하면 같은 char가 없기 때문에 


time complexity : O(n + m)
worst case : O(2n), prefix/suffix 매칭되는 것이 없는 pattern인 경우

* KMP를 multi pattern으로 확장한 버전이 Aho-Corasick 알고리즘
```
![kmp](https://dl.dropboxusercontent.com/u/5061852/kmp.jpg)

- BM algorithm
```
kmp 알고리즘과 자주 비교되는 string matching 알고리즘이다.
기본 아이디어는 두가지

1. 패턴을 뒤에서부터 비교한다
2. last occurrence table을 사용한다
 
text    : abcabcabcabda
pattern : abcabd

현재 text[5]=c에서 mismatch
'c'의 pattern에서 last occurrence는 
pattern[2]이므로 text와 align을 하면

text    : abcabcabcabda
pattern :    abcabd

다시 pattern의 끝부터 비교시작
text[8]=c에서 mismatch
다시 align

text    : abcabcabcabda
pattern :       abcabd

다시 뒤에서부터 비교하면 
match found

time complexity : O(n+m)
worst case : O(nm), text/pattern 둘다 동일한 문자가 반복되는 경우
Galil rule : O(n+m) for worst case
```
![bm](https://dl.dropboxusercontent.com/u/5061852/bm.jpg)

- references
  - [reference 1](http://www.enseignement.polytechnique.fr/informatique/profs/Jean-Jacques.Levy/00/pc4/strmatch/e.html)
  - [reference 2](http://jakeboxer.com/blog/2009/12/13/the-knuth-morris-pratt-algorithm-in-my-own-words/)
  - [reference 3](http://snisni.tistory.com/m/post/87)