- [reference](http://stackoverflow.com/questions/394809/does-python-have-a-ternary-conditional-operator/30052371#30052371)
- example
```
x = 'true' if 0 < 3 else 'false'
y = ('false', 'true')[0 < 3]
z = (lambda:'false', lambda:'true')[0 < 3]()
w = {True:'true', False:'false'}[0 < 3]
print x, y, z, w
....
true, true, true, true
```