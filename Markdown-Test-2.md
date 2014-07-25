## The Math Syntax

The syntax is the same as [**Tex**](http://en.wikipedia.org/wiki/TeX), expect one thing:

Because the characters such as \ and _ and * and so on have special meanings in Markdown language, you need to add an extra \ character before them to escape them to make the Math renders correctly.

For example in TeX syntax it starts with \[ but here you need to add an extra \ to escape it, thus \\[

And so on… Luckily you don't have to escape every \ characters, normally escape the beginning \[ and ending \] is enough, and perhaps \\ to \\\. 

#### The Quadratic Formula

$$x = {-b \pm \sqrt{b^2-4ac} \over 2a}$$

#### The Lorenz Equations

\\[\begin{aligned}
\dot{x} & = \sigma(y-x) \\\
\dot{y} & = \rho x - y - xz \\\
\dot{z} & = -\beta z + xy
\end{aligned} \\]

#### The Cauchy-Schwarz Inequality

\\[ \left( \sum\_{k=1}^n a_k b_k \right)^2 \leq \left( \sum\_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right) \\]