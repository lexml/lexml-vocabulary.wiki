...

Ela está registrada no *commit* [??](https://github.com/lexml/lexml-vocabulary/tree/??/data/RDF-v1.0) da pasta `/data/RDF-v1.0`.

Em seguida foi realizada a normalização dos arquivos XML via *xml_normalized*, e a geração de *checksum*:

```sh
cp data/RDF-v1.0/*.rdf.xml /tmp
php src/xml_normalized.php  /tmp/autoridade.rdf.xml > data/RDF-v1.0/autoridade.rdf.xml
php src/xml_normalized.php  /tmp/evento.rdf.xml > data/RDF-v1.0/evento.rdf.xml
php src/xml_normalized.php  /tmp/lingua.rdf.xml > data/RDF-v1.0/lingua.rdf.xml
php src/xml_normalized.php  /tmp/localidade.rdf.xml > data/RDF-v1.0/localidade.rdf.xml
php src/xml_normalized.php  /tmp/tipoConteudo.rdf.xml > data/RDF-v1.0/tipoConteudo.rdf.xml
php src/xml_normalized.php  /tmp/tipoDocumento.rdf.xml > data/RDF-v1.0/tipoDocumento.rdf.xml
cd data/RDF-v1.0
sha3sum -a 256 *.* | grep -v sha3-256sum > sha3-256sum.txt
cd ../..
```

As alterações do commit "65ac544a8c480d84e880d382ccc77cf947c142ea", [conforme `git diff -w`](https://github.com/okfn-brasil/lexml-vocabulary/commit/65ac544a8c480d84e880d382ccc77cf947c142ea), podem ser rastreadas:  foram afetados apenas o espaçamento dos elementos e a ordem dos atributos. Está  é a "versão 1.0" do vocabulário.

## Preparo dos arquivos CSV

Arquivos CSV obtidos dos originais (v1):
```sh
 php src/vocLexMLRdf2csv.php data/RDF-v1.0/autoridade.rdf.xml    > data/autoridade.csv
 php src/vocLexMLRdf2csv.php data/RDF-v1.0/localidade.rdf.xml    > data/localidade.csv
 php src/vocLexMLRdf2csv.php data/RDF-v1.0/tipoDocumento.rdf.xml > data/tipoDocumento.csv
```

A primeira versão foi gerada no commit "138f1b1b7ef839aa0910575ffef2a3167cbec7f1".
Depois desta primeira versão das planilhas, as atualizações (novos *commits*) correspondem às modificações de manutenção ou revisão previstas pelo projeto. Uma versão de planilha mais amigável é oferecida na interface de planilha colaborativa, ver link no inicio deste documento.

Os arquivos CSV são posteriormente transformados ou integrados aos arquivos XML RDF, consolidando a versão final de produção dos vocabulários.

PS: os arquivos CSV e seu descritor podem ser validados localmente com [Goodtables](https://github.com/frictionlessdata/goodtables-py), através do comando `goodtables datapackage.json`. Duplicações por exemplo de *autoridade* devem ser removidas.

### Manutenção e revisão

Cada processo de manutenção ou revisão requer seu próprio documento. Ver:

* (em construção) [Preparo da v1.1](preparo_v1.1.md)

* (futuro) Preparo da v1.2

