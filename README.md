# 2D-NRCHNS
A source code for the pseudospectral solver for the two-dimensional Nonreciprocal Cahn-Hilliard-Navier-Stokes equations.

Author: Nadia Bihari Padhan (nadia_bihari.padhan@tu-dresden.de).
Institute: Institute of Scientific Computing, TU Dresden, Germany.

Cite at Non-reciprocal Binary-fluid Turbulence, Biswajit Maji, Nadia Bihari Padhan†, Axel Voigt, and Rahul Pandit (https://arxiv.org/pdf/2602.06928)

DNSs of coupled Cahn-Hilliard-Navier-Stokes equations using pseudospectral method.

main program: main.c parameters and global variables: global.h all macros: macro.h

Time integration: etdRK-2 method.

The program involves calculations for nonreciprocal Cahn-Hilliard-Navier-Stokes (NRCHNS) equations.

The program uses cuFFT library provided by NVIDIA GPU machines.

The Makefile contains the links to all the source files and the whole program can be simply compiled using the command "makefile" in the terminal.
