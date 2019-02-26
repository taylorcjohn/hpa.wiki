# hpa : optimization applications

Note that *hpa* is referenced here as a *function* which is true from a Python perspective, but the code
actually return not a single value but a sorted list of tuples, each comprising a text representation of the approximation, the error and finally an evaluation of the approximation.  For example:
```
(6 / 1)  * sqrt(7)                  0.000000000000002	15.874507866387544
```

## Geometric programming

Code in a separate project *jom* provides a framework for implementing GP problems and automatically submits
the problem to all available solvers *cp.installed_solvers()*
after which function *hpa* is applied to the floating point results in an attempt to find close numerical 
relations (e.g that the result is very close to a particular fraction or square root of a small integer).

Of course, real-world optimisation problems are unlikely to have very simple results, but *hpa*
can be used to help discover relationships in elementary test problems.  It could be useful to solve an optimisation problem in stages constraint-by-constraint, learning the ways in which each constraint influences
a final solution.

### geometric programming operation

In this simple example the constraints are expressed using the square root function
sqrt(7):
```
  x = cp.Variable(5)

  obj = cp.Minimize(x[0] + cp.norm(x, 1))

  constraints = [x >= math.sqrt(7)]
```

and the calculated optimal value for each of the four solvers
```
  ECOS
  ECOS_BB
  SCS
  OSQP
```
are also closely related to sqrt(7).  Function *hpa* is able to tease
out the relationship and identify a factor sqrt(7) from the result.

Note that is only made possible because GP can provide exact or nearly-exact
solutions so that a "signal" can be injected into the problem and retrieved from
the calculated solution.  Different solvers return slightly different results e.g.
```
  ECOS  15.874507860360866
  SCS   15.874507866355028
  OSQP  15.874507866387543
```
python jom\_example.py

    optimal value with ECOS 15.874507860360866

    top 2 best approximations to 15.874507860360866
     approximation             error                value          
     6 / 1  * sqrt(7)          0.000000006026678    15.874507866387544
     999 / 109  * sqrt(3)     -0.000023853376387    15.874484006984479

    optimal value with ECOS_BB 15.874507860360866

    top 3 best approximations to 15.874507860360866
     approximation             error                value          
     6 / 1  * sqrt(7)          0.000000006026678    15.874507866387544
     999 / 109  * sqrt(3)     -0.000023853376387    15.874484006984479
     556 / 67  * cbrt(7)      -0.000034164518356    15.874473695842511

    optimal value with SCS 15.874507866355028

    top 2 best approximations to 15.874507866355028
     approximation             error                value          
     6 / 1  * sqrt(7)          0.000000000032516    15.874507866387544
     999 / 109  * sqrt(3)     -0.000023859370549    15.874484006984479

    optimal value with OSQP 15.874507866387543

    top 2 best approximations to 15.874507866387543
     approximation             error                value          
     6 / 1  * sqrt(7)          0.000000000000002    15.874507866387544
     999 / 109  * sqrt(3)     -0.000023859403063    15.874484006984479
```
but with sufficient precision to allow the sqrt(7) component to be identified
with high probability.  See README for project hpa:

<https://github.com/taylorcjohn/hpa/blob/master/README.md>

### hpa can provide solution insight

Many new problem-solving technologies such as neural networks and deep learning provide solutions but
at the expense of opacity; it is very difficult or impossible to discover how
solutions have been achieved.  It is hoped that use of hpa() may provide insights
into at least some machine-assisted solutions.

### sanity checker

The value sqrt(7) is arbitrary but serves as a marker.  It is the multiplier 6 in
```
6 / 1  * sqrt(7)
```
which is of interest.  This particular problem may have a simple solution but is easy to make an
arithmetic mistake (e.g. miscalculating by a factor 2 or inadvertently inverting the result)
so use of hpa may serve as a sanity checker.

In more complex problems it may be much more difficult to derive such a multiplier.