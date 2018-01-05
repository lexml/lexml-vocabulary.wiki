Reproduzindo e adaptando diagramas do [LexML Parte 1 - Modelo de Referencia](http://projeto.lexml.gov.br/documentacao/Parte-1-Modelo-de-Referencia.pdf). 

Diagramas gerados pelos scripts abaixo através de https://yuml.me/diagram/scruffy/class/draw

## Figura 0
Na Wikipedia é apresentado [padrão FRBR](https://en.wikipedia.org/wiki/Functional_Requirements_for_Bibliographic_Records), que conceitua *obra intelectual*, *expressão da obra*, *manifestação da obra*, etc.

![](http://filmstandards.org/fsc/images/8/81/Frbr-model-1.png)
<!-- ![](https://upload.wikimedia.org/wikipedia/commons/8/80/FRBR-Group-1-entities-and-basic-relations.svg) -->

Quando a obra é um artigo científico ou o texto de uma lei, a obra e sua "expressão original oficial" são identificadas por um [DOI](https://es.wikipedia.org/wiki/Identificador_de_objeto_digital) (artigo científico - [exemplo](http://doi.org/10.1080/19386389.2012.699834)) ou por uma URN LEX (lei - [exemplo](http://lexml.gov.br/urn/urn:lex:br:federal:lei:2008-06-19;11705))... Ao passo que livros não costumam usar DOI, mas ISBN, que se aplica apenas à manifestação da obra &mdash; livros capa dura, capa mole e eBook possuem ISBNs diferentes, apesar de possuírem o mesmo conteúdo.

O padrão LexML permite a identificação unívoca de todos, *obra, expressão e manifestação*. 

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

[F1 Work]-.->SeRealizaComo[F22 Self-contained Expression]

[F1 Work]^---isA[F16 Container Work]
[F1 Work]^---isA[F14 Individual Work]
[F1 Work]^---isA[F15 Complex Work]
[F16 Container Work]^---isA[F19 Publication Work]
[F19 Publication Work]^---isA[F18 Serial Work]
[F15 Complex Work]^---isA[F18 Serial Work]
```

## Tradução do 1-2

![](https://yuml.me/d1fec836.png)

```
[F1 Obra|Conceitos;Copyright]
[F2 Expresssão|Símbolos]

[F2 Expresssão]^---isA[F22 Expresssão auto-contida]
[F2 Expresssão]^---isA[F23 Fragmento de Expresssão]
[F22 Expresssão auto-contida]^---isA[F24 Expresssão Publicada]

[F1 Obra]-.->SeRealizaComo[F22 Expresssão auto-contida]

[F1 Obra]^---isA[F16 Container de Obra]
[F1 Obra]^---isA[F14 Obra Individual]
[F1 Obra]^---isA[F15 Obra Complexa]
[F16 Container de Obra]^---isA[F19 Obra Publicada]
[F19 Obra Publicada]^---isA[F18 Obra Seriada]
[F15 Obra Complexa]^---isA[F18 Obra Seriada]
```

-------

Conferir nas definições do padrão FRBR quais as relações de composição. Por exemplo uma obra (F1) pode  ter uma ou mais expressões (F2)  ... Ver diagramas UML já esboçados, como por exemplo  https://wiki1.hbz-nrw.de/download/attachments/3900346/FRBRoo_Kernmodell.jpg?version=1&modificationDate=1325583563530
