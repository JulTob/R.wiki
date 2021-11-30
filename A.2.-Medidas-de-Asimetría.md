# Medidas de asimetría
## Positiva
Si desciende más rápidamente por derecha (arriva)

## Negativa
Desciende más rápido por abajo

# Coeficiente de Asimetría de Pearson
```R
AsimPearson = ( media(x) - mediana(x)) / desvTip(x)

```

# Coeficiente de Asimetría de Fisher
```R
AsimPearson = sumak( (xi - media(x))**3 * ni 
              / n*desvTip(x)

> library(moments)
> skewness(x)


```