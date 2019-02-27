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

Ordinarily it makes sense to limit precision to realistically low numbers of significant digits.  To quote a dimension to unmeasurable accuracy or to convert estimated finger-in-the-air budgets from one currency to another using a six-digit conversion rate is usually absurd.  Journalists are often guilty of these numerical excesses but so too are some scientists.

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
