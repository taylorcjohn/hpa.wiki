# hpa applications : recreational mathematics

*hpa* can be used to discover *hidden* values in high precision floating point values

## Mills' constant

This investigation was inspired by a Numberphile video presented by mathematician James Grime: [Awesome Prime Number Constant](https://youtu.be/6ltrPVPEwfo) about the remarkable Mills' constant:

1.3063778838630806904686144926... (sequence A051021 in the OEIS))

and the corresponding Wikipedia article: [Mills' constant](https://en.wikipedia.org/wiki/Mills%27_constant)

*hpa* was used to recreate the sequence of [fractional representations](https://en.wikipedia.org/wiki/Mills%27_constant#Fractional_representations)
```
 1/1, 3/2, 4/3, 9/7, 13/10, 17/13, 47/36, 64/49, 81/62, 145/111, 226/173,
 307/235, 840/643, 1147/878, 3134/2399, 4281/3277, 5428/4155, 6575/5033,
 12003/9188, 221482/169539, 233485/178727, 245488/187915, 257491/197103,
 269494/206291, 281497/215479, 293500/224667, 305503/233855, 317506/243043,
 329509/252231, 341512/261419, 353515/270607, 365518/279795, 377521/288983,
 389524/298171, 401527/307359, 413530/316547, 425533/325735, 4692866/3592273...
```
By suitable choices of threshold (-t 1e-16) and numerator/denominator limit (-n 500000) *hpa* is able to reproduce this sequence as far as 425533/325735.  Note that the next approximation has numerator (4692866) an order of magnitude higher than 425533:
```
hpa.py -s -v 1.30637788386308069 -2 1 -3 1 -n 500000 -t 1e-16 -x 40

 settings: nd 500000 sm 1 cm 1 thr 1e-16

 top 40 best approximations to 1.3063778838630806

 approximation                       error              value          

 (425533 / 325735)  ratio           -0.000000000000431	1.306377883862649
 (413530 / 316547)  ratio           -0.000000000010130	1.306377883852951
 (401527 / 307359)  ratio           -0.000000000020408	1.306377883842673
 (389524 / 298171)  ratio           -0.000000000031320	1.306377883831761
 (377521 / 288983)  ratio           -0.000000000042925	1.306377883820155
 (365518 / 279795)  ratio           -0.000000000055293	1.306377883807788
 (353515 / 270607)  ratio           -0.000000000068500	1.306377883794580
 (341512 / 261419)  ratio           -0.000000000082636	1.306377883780445
 (329509 / 252231)  ratio           -0.000000000097802	1.306377883765279
 (317506 / 243043)  ratio           -0.000000000114114	1.306377883748966
 (305503 / 233855)  ratio           -0.000000000131709	1.306377883731372
 (293500 / 224667)  ratio           -0.000000000150742	1.306377883712339
 (281497 / 215479)  ratio           -0.000000000171398	1.306377883691682
 (269494 / 206291)  ratio           -0.000000000193895	1.306377883669186
 (257491 / 197103)  ratio           -0.000000000218489	1.306377883644592
 (245488 / 187915)  ratio           -0.000000000245488	1.306377883617593
 (233485 / 178727)  ratio           -0.000000000275262	1.306377883587818
 (221482 / 169539)  ratio           -0.000000000308264	1.306377883554816
 (12003 / 9188)  ratio               0.000000000333698	1.306377884196778
 (6575 / 5033)  ratio                0.000000021958497	1.306377905821578
 (5428 / 4155)  ratio               -0.000000025860674	1.306377858002407
 (4281 / 3277)  ratio               -0.000000099304033	1.306377784559048
 (3134 / 2399)  ratio               -0.000000226505849	1.306377657357232
 (1147 / 878)  ratio                 0.000000248255370	1.306378132118451
 (840 / 643)  ratio                 -0.000001523054372	1.306376360808709
 (307 / 235)  ratio                  0.000005094860324	1.306382978723404
 (226 / 173)  ratio                 -0.000019502360191	1.306358381502890
 (145 / 111)  ratio                 -0.000071577556774	1.306306306306306
 (81 / 62)  ratio                    0.000073729040145	1.306451612903226
 (64 / 49)  ratio                   -0.000255434883489	1.306122448979592
 (47 / 36)  ratio                   -0.000822328307525	1.305555555555556
 (17 / 13)  ratio                    0.001314423829227	1.307692307692308
 (13 / 10)  ratio                   -0.006377883863081	1.300000000000000
 (9 / 7)  ratio                     -0.020663598148795	1.285714285714286
 (4 / 3)  ratio                      0.026955449470253	1.333333333333333
 (3 / 2)  ratio                      0.193622116136919	1.500000000000000
 (1 / 1)  ratio                     -0.306377883863081	1.000000000000000
```
Note that square root and cube roots are suppressed by setting the respective maximums to 1 (-2 1 -3 1) 

## Pi is approximately the cube root of 31

In another Numberphile video on [Transcendental Numbers](https://www.youtube.com/watch?v=seUU2bZtfgM) presenter
mathematician Simon Pampena states that Pi can be approximated by the cube root of 31.  This can be
verified using *hpa* by suppressing square root matching (-2 1), increasing the cube root limit to 31 (-3 31) and reducing the numerator limit to 1 (-n 1):

```
hpa.py -s -2 1 -3 31 -n 1 -x 1

 settings: nd 1 sm 1 cm 31 thr 1e-09

 top 1 best approximations to 3.141592653589793

 approximation                       error              value          

 (1 / 1)  * cbrt(31)                -0.000212001198400	3.141380652391393
```

This isn't a very good approximation compared to the fraction 355/113 but it is easy to remember.

Note that limiting results to a single approximation (-x 1) isn't a good idea because it prevents
the possibility of checking the relative error sizes of the *top* result and other approximations.

Showing five results shows that cbrt(31) is substantially better than other cube roots:

```
hpa.py -s -2 1 -3 31 -n 1 -x 5

 settings: nd 1 sm 1 cm 31 thr 1e-09

 top 5 best approximations to 3.141592653589793

 approximation                       error              value          

 (1 / 1)  * cbrt(31)                -0.000212001198400	3.141380652391393
 (1 / 1)  * cbrt(30)                -0.034360147635935	3.107232505953859
 (1 /            1)  * cbrt(29)                -0.069275827903946	3.072316825685847
 (1 / 1)  * cbrt(28)                -0.105003681714131	3.036588971875662
 (1 / 1)  * cbrt(26)                -0.179096585182423	2.962496068407370
```

## Magic tricks

I like mathematical games of the "think of a number" variety where the
'magician' invites someone to think of a number then must apply various
apparently unrelated numerical operations to their hidden number
then answer a question about the result.  Miraculously the magician is able
to reveal the original number.

One good trick involves repeating a three digit number twice which the subject
may not realise is equivalent to multiplying the original number by 1001.  The
subject may also not know that 1001 is 7 x 11 x 13.  By a process of
disguised division operations the original number can be revealed.

This approximation program *hpa* can be used to uncover hidden numbers
in a similar way but without any manipulation or questioning.  For example,
the ratio 2589 / 7741 can be *uncovered*:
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
For example, dividing 123 by 789 produces 0.155893536121673 but *hpa*
shows this to be "approximated" by 41/263 because 123 and 789 share the
factor 3.

Even harder to discover, *hpa* can find hidden roots and 'special' numbers like Pi and e as well as reciprocal values (-r).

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

Nevertheless, I think it is surprising that *hpa* works as well as it does.