# hpa applications

Record of hpa applications


## Geometric programming

The job project provides a framework for implementing GP problems and automatically submits
the problem to all available solvers *cp.installed_solvers()*
after which function *hpa()* is applied to the floating point results in an attempt to find close numerical 
relations (e.g that the result is very close to a particular fraction or square root of a small integer).

Of course, real-world optimisation problems are unlikely to have such simple results, but hpa()
can be used to help discover relationships in elementary test problems.  It could be useful to solve an optimisation problem in stages constraint-by-constraint, learning the ways in which each constraint influences
a final solution. 
