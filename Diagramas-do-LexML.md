Reproduzindo e adaptando diagramas do [LexML Parte 1 - Modelo de Referencia](http://projeto.lexml.gov.br/documentacao/Parte-1-Modelo-de-Referencia.pdf). 

## Figura 1

![](https://yuml.me/79e4a751.png)

```
[F1 Work]^---isA[F16 Container Work]
[F1 Work]^---isA[F14 Individual Work]
[F1 Work]^---isA[F15 Complex Work]
[F16 Container Work]^---isA[F19 Publication Work]
[F19 Publication Work]^---isA[F18 Serial Work]
[F15 Complex Work]^---isA[F18 Serial Work]
```

