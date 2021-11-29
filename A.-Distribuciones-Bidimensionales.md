# Distribuciones Bidimensionales

Estudio Conjunto de dos características en una población.

```
     Pelo| Negro  |  Rojo  | Rubio
Ojos     
_________
Azules   |  3     |    5   |   10      | 18
________________________________________
Verdes   |  5     |    8   |    5      | 18
________________________________________
Marrones |  12    |    7   |    5      | 24
______________________________________  ___
            20    |   20   |    20     |60

```
Característica A: Ojos
Caracterísitca B: Pelo

Distribuciones Marginales:
Ponderación independiente, las medidas de los bordes.


## Distribuciones condicionadas
N(A|Bj) : Distribución de A dado un Bj específico, fijado.
```
N(Ojos| Pelo Rojo ):
Azules  |    5   |   
__________________
Verdes  |    8   |   
_________________
Marrones|    7  
         _________
            20



## Representación gráfica
Nube de puntos

```R
x <- c(3:9)
y<-c(4:10)
plot(x,y)
```


Ajuste lineal de minimos cuadrados
```
ajus<-lm(y~x)
Coefficients:
(Intercept)            x  
          1            1  

```
intercept es el cruce en origen x=0 y x es la pendiente