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

# reasons for high precision

Ordinarily it makes sense to limit precision to realistically low numbers of significant digits.  To quote a dimension to unmeasurable accuracy or to convert estimated finger-in-the-air amounts from one currency to another using a six-digit conversion rate is usually absurd.  Journalists are often guilty of these numerical excesses but so too are some scientists.

However, there can be good reasons for retaining many digits because there may be important details lurking in precise calculation and it may be possible to discover surprising traces of previous operations.

This project provides a mechanism for discovering accurate rational approximations and also permits discovery of
a variety of mathematical combinations with small integer roots, common numbers such as Pi, e, Phi and reciprocal relations.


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
derive but when the results are expressed numerically the solutions are less obvious.

### Project name

Although *high precision approximation* is a bit clumsy, the intention is to remind users
that this mechanism requires the floating point input values to generally be expressed with
high precision i.e. to many decimal places or significant digits.

It was tempting to contrive the name abbreviation to be *hap* because *hap.py* would be
rather amusing.  But the name remains *hpa.py* (for now...)

## extreme approximation

Suppose you divide 2589 by 7741 to obtain 0.334452913060328

Now, can you discover the numerator and denominator you used from this value or a nearly similar value?

If you remove the last two digits to obtain the slightly less precise 0.3344529130603 and use *hpa* you can
still discover 2589 and 7741:
```
top 3 best approximations to 0.3344529130603

 approximation                       error              value          

 (2589 / 7741)  ratio                0.000000000000028	0.334452913060328
 (857 / 8103)  * sqrt(10)            0.000000000029210	0.334452913089510
 (1667 / 9057)  * cbrt(6)           -0.000000000589153	0.334452912471147
```
The original two integers are given in the ‘approximation’ 

```
(2589 / 7741)  ratio
```

The second-best estimate is correct to ten decimal places which is extremely close.  But the best estimate is more than a thousand times better still.  It seems reasonable to guess that the source of the original value was
the division of 2589 by 7741.

Repeating the operation with the second value, also slightly truncated to 0.3344529130895:
```
 top 3 best approximations to 0.3344529130895

 approximation                       error              value          

 (857 / 8103)  * sqrt(10)            0.000000000000010	0.334452913089510
 (2589 / 7741)  ratio               -0.000000000029172	0.334452913060328
 (1667 / 9057)  * cbrt(6)           -0.000000000618353	0.334452912471147
```
shows that this time the ‘approximation’ 
```
(857 / 8103)  * sqrt(10) 
```
is found.

Notice that the third-best estimate is the same in each case.

Using the same numerator/denominator or limit as in these examples (10000) but turning off square root
and cube root matching shows only rational matches:
```
hpa.py -s -v 0.3344529130603 -n 10000 -3 1 -2 1

 settings: nd 10000 sm 1 cm 1 thr 1e-09

 top 10 best approximations to 0.3344529130603

 approximation                       error              value          

 (2589 / 7741)  ratio                0.000000000000028	0.334452913060328
 (1892 / 5657)  ratio               -0.000000022835799	0.334452890224501
 (697 / 2084)  ratio                 0.000000061987685	0.334452975047985
 (498 / 1489)  ratio                -0.000000260273195	0.334452652787105
 (199 / 595)  ratio                  0.000000868452305	0.334453781512605
 (100 / 299)  ratio                 -0.000004752525183	0.334448160535117
 (99 / 296)  ratio                   0.000006546399159	0.334459459459459
 (98 / 293)  ratio                   0.000018076700792	0.334470989761092
 (97 / 290)  ratio                   0.000029845560390	0.334482758620690
 (96 / 287)  ratio                   0.000041860458864	0.334494773519164
```
Of all fractions tested where neither numerator or denominator exceeds 10000 the ratio:
```
(2589 / 7741)  ratio
```
is overwhelmingly closer to approximating 0.3344529130603 than any other fraction.

