<!--
2018-02-25 12:00

2018-02-25 12:00 first version

-->
# Welcome to the hpa wiki

If you find *hpa* useful or intriguing please add some more examples to this wiki.

Of course, I'll be pleased to receive suggestions for alterations to the code or documentation.

Please also let me know if you find errors or have difficulty using *hpa*.

Thanks, 

John Taylor


# hpa : high precision approximation

Find rational approximations and other matches to floating point values

The name "high precision approximation" is a deliberate apparent
oxymoron - it only works well with high internal precision
even though the intention is approximation...

### Rationale

To obtain insight into numerical solutions and hints to underlying symmetry

This function attempts to find close approximations using simple
fractions or measures using common roots such as sqrt(2)

### Summary

A long time ago I wrote a simple program to find close rational
approximations to numbers and to show how closely the fractions
approximate the values in question.  For example to find successively
better approximations to Pi : 3/1... 22/7, 179/57... 355/113 etc.

This last fraction (355/113) is an extremely close match to Pi, the
next (slightly better) approximation is 52163/16604.

I decided that it may be useful to apply this exploration to answers
from optimisation methods to try to uncover hidden representations
that would otherwise be difficult to understand. 

For example, if a value is shown to be 7.853981633974 the function can
discover that it is actually extremely close to 5/2 * Pi which may be
useful to help understand the problem.

Optimisation methods often give exact solutions to optimisation
problems but these may be disguised rational answers such as 3/7 or
sqrt(2)/2

The function may have other “guessing” applications

The project could look for sample problems with exact solutions
which can be better interpreted using hpa()

These problems may have analytic solutions which are relatively easy to
derive but when the results are expressed 
numerically the solutions are less obvious

### Magic tricks

I like mathematical games of the "think of a number" variety where the
'magician' invites someone to think of a number then must apply various
apparently unrelated numerical operations to their hidden number
then answer a question about the result.  Miraculously the magician is able
to reveal the original number.

One good trick involves repeating a three digit number twice which the subject
may not realise is equivalent to multiplying the original number by 1001.  The
subject may also not know that 1001 is 7 x 11 x 13.  By a process of
disguised division operations the original number can be revealed.

This approximation program (hpa) can be used to uncover hidden numbers
in a similar way but without any manipulation or questioning.  For example,
the ratio 2589 / 7741 can be 'uncovered':
```
python hpa.py -x 2 -n 10000 -v 0.334452913060328

top 2 best approximations to 0.334452913060328

 approximation             error                value          

 2589 / 7741  ratio        0.000000000000000	0.334452913060328
 857 / 8103  * sqrt(10)    0.000000000029182	0.334452913089510
```
but only when the internal numerator/denominator limit is raised ("-n 10000")
from the default 1000.  Otherwise the ratio can't be discovered:
```
top 2 best approximations to 0.334452913060328

 approximation             error                value          

 120 / 773  * cbrt(10)     0.000000078923923	0.334452991984251
 155 / 964  * cbrt(9)      0.000000398737437	0.334453311797765
```

However, if there are common factors the revealed answer may be different.
For example, dividing 123 by 789 produces 0.155893536121673 but hpa
shows this to be "approximated" by 41/263 because 123 and 789 share the
factor 3.

Even harder to discover, hpa can find hidden roots and 'special' numbers like Pi and e as well as reciprocal values (-r).

For example, 7 / 11 * the cube root of 3 can be "untangled" from the value
0.917795181104714 which is many orders of magnitude closer to
(7 / 11) * cbrt(3) than the next best approximation: (453 / 844) * cbrt(5).

The main disadvantage of this party trick is that it requires very precise
arithmetic which is likely to be tiresome and error-prone in a party atmosphere.

The original calculation is apparent as the precision is reduced digit by digit:
```
0.917795181104714
0.91779518110471
0.9177951811047
0.917795181104
0.91779518110
0.9177951811
0.917795181
0.91779518
```
but the original representation becomes the third most likely
after removing one more digit:
```
top 10 best approximations to 0.9177951

 approximation             error                value          

 308 / 723  * cbrt(10)     0.000000037662269	0.917795137662269
 453 / 844  * cbrt(5)      0.000000046735241	0.917795146735241
 7 / 11  * cbrt(3)         0.000000081104714	0.917795181104714
 244 / 553  * cbrt(9)     -0.000000429430986	0.917794670569014
 178 / 371  * cbrt(7)     -0.000000624168503	0.917794475831497
 159 / 245  * sqrt(2)      0.000000640478866	0.917795740478866
 159 / 490  * sqrt(8)      0.000000640478866	0.917795740478866
 551 / 953  * cbrt(4)     -0.000000787686802	0.917794312313198
 448 / 615  * cbrt(2)      0.000001046915290	0.917796146915290
 882 / 961  ratio         -0.000001135379813	0.917793964620187
```

Nevertheless, I think it is surprising that hpa() works as well as it does.