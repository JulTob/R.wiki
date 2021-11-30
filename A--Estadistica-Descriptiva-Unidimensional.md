# Una única variable
**X**

# Frecuencia Total:
   nº de datos

# Frecuencia absoluta iesima
   nº de observaciones de modo i

La suma de todas las frecuencias absolutas es la frecuencia total.
Suma(ni) = n

# Frecuencia relativa

f(i) = ni / n

suma(fi) = 1


# Frecuencia acumulada

EN un grupo ordenado:

Ni = suma(n1..ni)

Nk = suma (n1.todo.nk) = n


# Frecuencia relativa acumulada

Fi = suma(f1..fi)

Fk = suma(f1.todo.fk) = 1


# Tabla de frecuencia
```Excel
Modo i | ni | fi | Ni | Fi
M1     | n1 | fi | Ni | Fi
...
Mk     | nk | fk | Nk | Fk
         +n   +1   =n   =1
```



```R
> x   <- c(11,16,5,10,5,9,9,11,9,4,8,13,7,12,8,12,8,7,11,8,10,8,10,12,10 )
> n   <- length(x)    [1] 25
> E   <- mean(x)      [1] 9.32
> Mdn <- median(x)    [1] 9
> quantile(x)
  0%  25%  50%  75% 100% 
   4    8    9   11   16 
> var <- var(x)      [1] 7.31
> sd <- sd(x)        [1] 2.703701   sqrt(var)
> summary(x)
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   4.00    8.00    9.00    9.32   11.00   16.00 

```