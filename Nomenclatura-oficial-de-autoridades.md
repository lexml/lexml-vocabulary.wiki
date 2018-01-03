
Muitos nomes definidos pelo vocabulário, requerem sua pós-coordenação com outros nomes, tipicamente nos nomes de hierarquias, e nas autoridades dependentes de suas respectivas jurisdições.

Apesar de algoritmos simples permitirem a concatenação de dois nomes formando (por pós-coordenação) o nome oficial correto, o comportamento irregular do nome oficial não é raro:

1. Vocábulos que possuem um *broader-term* pode ou não requer seu uso do seu termo-pai na expressão oficial do nome. Cabe portanto estabelece algoritmo genérico de formação de nome, para permitir a sua expressão em *nome completo*. 
 
2. Vocábulos com prefixo opcional no nome. Exemplo: "Maranhão" ou "Estado do Maranhão". O *template* `"Estado do $nome"` não é único, precisa ser flexionado por exemplo "Estado de São Paulo" é neuro, não usa o "do" masculino.

3. Indefinição da autoridade sem jurisdição: não existe prefeitura sem saber de onde é a prefeitura. O vocábulo de autoridade "Prefeitura", portanto, sozinho carece de significado. Requer sua jurisdição, por exemplo `br;sp;capinas`. Neste caso convém adicionar o "vocábulo template", que vai permitir a correta concatenação com o nome da jurisdição para formar seu nome. No exemṕlo o template seria `Prefeitura Municipal de $nomeFinalJurisdicao".  

----

Outros problemas que podem surgir, em geral como consequência ou falta de consistência numa das situação lembradas acima:

* Misturar nome de jurisdição ao nome da autoridade. Deve-se evitar redundância na URN LEX. <br>Como solução, quando o nome oficial assim o exigir, oferecer um "apelido oficial preferível como título", preservando a consistência do nome canônico.

* Concatenação do nome não funciona como nome oficial. <br/>Exemplo: o nome oficial requer prefixo "Estado do"  ou  "Estado de", não tem um algoritmo automático para decidir, logo precisa ser um metadado de apoio no vocabulário de localidade.   

* ...

Ilustrações concretas:
* [urn:lex:br;justica.trabalho;regiao.16:tribunal.regional.trabalho;tribunal.pleno:acordao](http://lexml.gov.br/urn/urn:lex:br;justica.trabalho;regiao.16:tribunal.regional.trabalho;tribunal.pleno:acordao:2009-09-10;0008900-88.2009.5.16.0000)
* [urn:lex:br;justica.trabalho;regiao.12:tribunal.regional.trabalho;turma.2:acordao](http://lexml.gov.br/urn/urn:lex:br;justica.trabalho;regiao.12:tribunal.regional.trabalho;turma.2:acordao:2002-05-28;ro-v-0078592001,82911)

