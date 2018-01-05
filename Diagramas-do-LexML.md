Reproduzindo e adaptando diagramas do [LexML Parte 1 - Modelo de Referencia](http://projeto.lexml.gov.br/documentacao/Parte-1-Modelo-de-Referencia.pdf). 

Diagramas gerados pelos scripts abaixo através de https://yuml.me/diagram/scruffy/class/draw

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

## Figura 2

![](http://yuml.me/bbac6352.png)

```
[F2 Expression]^---isA[F22 Self-contained Expression]
[F2 Expression]^---isA[F23 Expression Fragment]
[F22 Self-contained Expression]^---isA[F24 Publication Expression]
```
## Adaptação 1-2

![](http://yuml.me/9b2dc6b1.png)

```
[F1 Work|Conceitos;Copyright]
[F2 Expression|Símbolos]

[F2 Expression]^---isA[F22 Self-contained Expression]
[F2 Expression]^---isA[F23 Expression Fragment]
[F22 Self-contained Expression]^---isA[F24 Publication Expression]

[F1 Work]^---isA[F16 Container Work]
[F1 Work]^---isA[F14 Individual Work]
[F1 Work]^---isA[F15 Complex Work]
[F16 Container Work]^---isA[F19 Publication Work]
[F19 Publication Work]^---isA[F18 Serial Work]
[F15 Complex Work]^---isA[F18 Serial Work]
```

