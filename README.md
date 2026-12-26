# br-geojson

GeoJSON pré-compilados dos estados e municípios brasileiros, enriquecidos com metadados do IBGE e prontos para uso via CDN.

## Diferencial

Diferente de outros datasets similares, cada feature já vem com nome, UF, código do IBGE e `hc-key`, prontos para uso — sem necessidade de joins em runtime.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `dist/estados.geojson` | Polígonos dos 26 estados + DF com metadados |
| `dist/estados-detalhado.geojson` | Mesmos estados e campos, com contorno mais fiel e ilhas como Fernando de Noronha |
| `dist/municipios/{UF}.geojson` | Polígonos dos municípios por estado, com a sigla em maiúsculas, como `SP.geojson` |
| `dist/municipios/all.geojson` | Todos os municípios em um único FeatureCollection |
| `dist/municipios-index.json` | Lookup `{ "cd_geocmu": índice }` para join em O(1) |

### Propriedades das features

**Estados:**
| Propriedade | Exemplo |
|---|---|
| `nome` | `"São Paulo"` |
| `sigla` | `"SP"` |
| `cd_geocuf` | `"35"` |
| `hc-key` | `"br-sp"` |

**Municípios:**
| Propriedade | Exemplo |
|---|---|
| `nome` | `"Campinas"` |
| `uf` | `"SP"` |
| `cd_geocmu` | `"3509502"` |
| `hc-key` | `"br-sp-3509502"` |

## CDN (jsDelivr)

```
https://cdn.jsdelivr.net/gh/henriquemalvar/br-geojson@1.0.0/dist/estados.geojson
https://cdn.jsdelivr.net/gh/henriquemalvar/br-geojson@1.0.0/dist/municipios/{UF}.geojson
https://cdn.jsdelivr.net/gh/henriquemalvar/br-geojson@1.0.0/dist/municipios/all.geojson
https://cdn.jsdelivr.net/gh/henriquemalvar/br-geojson@1.0.0/dist/municipios-index.json
```

O `estados-detalhado.geojson` não faz parte da versão 1.0.0. Ele estará na CDN a partir da próxima versão. Até lá, baixe o [arquivo do repositório](dist/estados-detalhado.geojson).

## Precisão

Os contornos são simplificados. Servem para mapas temáticos e visualização, não para medir área, definir divisa nem decidir em qual lado do limite um ponto está.

| | `estados.geojson` | `estados-detalhado.geojson` |
|---|---:|---:|
| Fonte | API de malhas do IBGE, v4 | API de malhas do IBGE, v4 |
| Qualidade pedida ao IBGE | `minima` | `intermediaria` |
| Data | publicado em 25/03/2026 | coletado em 26/12/2026 |
| Tamanho | 102 KB, 32 KB com gzip | 288 KB, 92 KB com gzip |
| Desvio mediano do contorno | 0,57 km | 0,13 km |
| Desvio de 95% do contorno | até 2,4 km | até 0,8 km |
| Maior desvio | 16,3 km, no MA | 11,0 km, no RS |
| Área divergente | 1,1% | 0,35% |

A referência é a qualidade `maxima` da mesma API, coletada em 26/12/2026. Ela também é uma representação do IBGE, então os números mostram a perda em relação a ela, não o erro no terreno. A API v4 não informa o ano da malha.

O desvio foi medido em pontos com no máximo 250 m entre si, nos dois sentidos, no maior polígono de cada UF, em projeção equivalente centrada na própria UF. As linhas de desvio mediano, de 95% e de área trazem a mediana das 27 UFs. Área divergente é a que pertence a só um dos dois contornos, dividida pela área de referência.

### Quando usar cada arquivo

- **`estados.geojson`**: mapa do Brasil inteiro, miniaturas e páginas em que o tamanho pesa.
- **`estados-detalhado.geojson`**: zoom em um estado ou região, impressão e telas grandes.
- **Malha completa do IBGE**: cálculo de área, divisas e localização de pontos perto do limite.

O arquivo detalhado inclui Fernando de Noronha, ausente no `estados.geojson`. Isso amplia o enquadramento automático do Brasil para leste e o de Pernambuco para leste e norte. Trindade e várias ilhas pequenas não aparecem em nenhum dos dois.

Os campos são os mesmos nos dois arquivos, mas a ordem dos estados é diferente. Para trocar um pelo outro, associe os dados por `cd_geocuf`, `sigla` ou `hc-key`, nunca pela posição.

Os arquivos de municípios usam a qualidade `minima`. Cerca de metade deles tem mais de 6,5% de área divergente da referência, e a diferença cresce nos municípios pequenos.

## Regenerar os dados

Requer Python 3.8+, sem dependências externas.

```bash
python3 build_ibge_geojson.py
# Para forçar reprocessamento:
python3 build_ibge_geojson.py --force
```

O `--force` regrava apenas os municípios. Para coletar os estados de novo, apague antes o arquivo correspondente em `dist/`.

## Fonte dos dados

[IBGE — Malhas Territoriais](https://servicodados.ibge.gov.br/api/docs/malhas) e [IBGE — Localidades](https://servicodados.ibge.gov.br/api/docs/localidades)

## Aviso

Este projeto fornece apenas limites geográficos, a partir de dados públicos. Não contém dados eleitorais, como votos, pesquisas ou resultados.

É um projeto independente, sem vínculo com o IBGE, o TSE, partidos ou candidatos. O uso por terceiros não significa participação, apoio ou concordância do autor, que não revisa nem responde pelos conteúdos criados com estes dados.

Para resultados oficiais de eleições, consulte o [TSE](https://www.tse.jus.br).

## Licença

Creative Commons [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) — Domínio Público. Faça o que quiser.

Os dados são de fonte pública do IBGE, sem restrições de uso.

## Crédito

Usou no seu projeto? O crédito é opcional, mas ajuda:

> Mapa: [br-geojson](https://github.com/henriquemalvar/br-geojson), por Henrique Malvar

A CC0 não exige atribuição. É só um pedido, não uma condição da licença.

## Projetos relacionados

- [tbrugz/geodata-br](https://github.com/tbrugz/geodata-br)
- [datasets/geo-countries](https://github.com/datasets/geo-countries)
- [johan/world.geo.json](https://github.com/johan/world.geo.json)
