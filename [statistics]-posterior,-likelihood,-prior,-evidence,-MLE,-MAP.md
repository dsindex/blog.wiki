- what we want to do?
  - estimate parameter S given evidence X, that is, estimate P(S | X).
  - for example, let's flip a coin 100 times and get 54 heads, 46 tails. then what is P(HEAD) and P(TAIL)?
  - evidence X => '54 heads, 46 tails'
  - parameter S => P(HEAD), P(TAIL) = 1 - P(HEAD)

- bayesian inversion
```
P(S | X) = P(X | S) * P(S) / P(X)

P(S) : prior probability, belief, we can assume that P(HEAD) is 0.4
P(S | X) : posterior probability, P(S) is changed after we observed the evidence X.
P(X | S) : likelihood of S, 
           probability of X given S
           likelihood of S given that X was observed = L(S | X)
           function of S given that X was observed
P(X) : evidence probability, observation probability, fixed

so, `posterior` is relative to `likelihood * prior`

```

- example
```
for example, get back to our coin example. 
we have evidence X = '54 heads, 46 tails'. 
and let's assume P(HEAD) = 0.4 for prior
then,
P(S) => P(HEAD) = 0.4, P(TAIL) = 0.6
P(X | S) = P(HEAD)^54 * P(TAIL)^46 = 0.4^54 * 0.6^46

hmm... wait

```