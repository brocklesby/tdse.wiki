Welcome to the tdse wiki!
## purpose
This software calculates the time integral of the Schrödinger equation for a 1-D electron in a soft Coulomb potential. 
## implementation
The solution is done using a Crank-Nicolson technique, using a simple in-house tridiagonal solver, called tri_ge.m, instead of the Matlab LAPACK-based routine.

