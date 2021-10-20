Welcome to the TP5-L3Math-UParis wiki!

* Compiler programme.c : 
```
gcc -Wall programme.c
```
* Compiler fib_r.c et fib_i.c de façon opti : 
```
gcc -O2 -o fib_r fib_r.c
gcc -O2 -o fib_i fib_i.c 
```
* Exécuter fib.r et fib.c de façon à comparer leur temps d'exécution : 
```
time ./fib_r
time ./fib_i
```