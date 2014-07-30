흥미로운 질문을 받았다.  

> sample mean과 global mean이 어째서 같은가? 증명할수 있나?

그래서 [답](https://answers.yahoo.com/question/index?qid=20080327173035AAiJUNx)을 찾았다.

* 증명

```pig
X는 random variable이고 'x1, x2, ..., xn'은 size n인 sample이라고 하자.  
global mean = μ
sample mean = m
sum(xi) = x1 + x2 + ... + xn

(1) m = sum(xi)/n

양변에 Expection을 취하면
(2) E(m) = E(sum(xi)/n)

상수를 밖으로 빼면
(3) E(m) = E(sum(xi))/n

Expection은 linear operator이므로 sum을 밖으로 뺄 수 있다. 
(4) E(m) = sum(E(xi))/n
  
E(xi)는 모든 i(1...n)에 대해서 동일한 값을 갖으므로
(4) E(m) = (n*E(Xi))/n = E(Xi)
   