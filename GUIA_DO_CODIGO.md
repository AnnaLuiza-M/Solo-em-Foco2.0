# Guia rápido do código — Solo em Foco

Este guia ajuda a equipe a localizar as partes do backend e explicar como o sistema funciona.

## Caminho de uma consulta

1. O usuário informa latitude e longitude, ou seleciona um ponto no mapa.
2. `consultar_solo()` recebe a requisição em `backend/app.py`.
3. `codigo_do_municipio()` procura o polígono do município no arquivo IBGE.
4. `consultar_rasters()` recupera CE, PST e pH daquele ponto nos três arquivos `.tif`.
5. `comparar_com_municipio()` recebe os valores do ponto e consulta as medianas municipais já existentes no CSV.
6. `interpretar()` produz as três explicações conjuntas e compara os valores com os referenciais da Bahia.
7. A API devolve JSON. O JavaScript da interface transforma esse JSON em cartões, textos e gráficos.

## Responsabilidade de cada arquivo

**`backend/app.py`**: cria as rotas HTTP. Por exemplo, `/api/consulta` devolve os três indicadores e as explicações, enquanto `/api/analise` fornece as correlações e os rankings municipais.

**`backend/dados.py`**: abre os CSVs e a malha do IBGE uma vez, identifica o município por coordenada e lê um valor de cada mapa GeoTIFF.

**`backend/interpretacao.py`**: contém as condições usadas nas mensagens de CE + PST, PST + pH e CE + pH. Compara também cada valor com a mediana e o P95 da Bahia, sem chamar esse posicionamento estatístico de risco.

**`scripts/processar_bahia_ibge.py`**: lê os GeoTIFFs, seleciona pixels válidos por município, calcula mediana, média, mínimo, máximo, P95, coincidências e correlações entre as medianas municipais. Salva `municipios_estatisticas.csv` e `metadados.json`.

**`frontend/app.js`**: apresenta os resultados que chegam da API. O frontend não deve inventar valores estatísticos; ele mostra os retornados pelo backend.

## Por que temos duas formas de comparar?

Na consulta individual, comparamos os valores do ponto com limites clássicos informativos e com a distribuição da Bahia. Isso produz uma explicação básica, mas não um diagnóstico de campo.

Na análise estadual, as correlações comparam **417 pares de medianas municipais**. O resultado descreve associação estatística, não comprova que um indicador causa o outro.

## Reprocessamento

Executar na raiz do projeto:

```powershell
python scripts/processar_bahia_ibge.py
```

Esse comando reescreve os CSVs e metadados em `data/`. Ele não deve ser executado para cada consulta ao site; os dados já são preparados antes.

## Como verificar

```powershell
python -m pytest -q
python -m uvicorn backend.app:app --reload
```

Abrir `http://127.0.0.1:8000` e testar o botão **Exemplo em Amargosa**, a aba de análise e a comparação entre cidades. Conferir também `/docs`.

## O que o sistema não faz

Não mede diretamente uma propriedade, não acompanha a mudança do solo ao longo dos anos, não prevê safras e não determina volume de irrigação. Essas funções exigiriam outras bases e validação agronômica.

## Comparação local e municipal

O endpoint `/api/consulta` devolve `comparacao_municipio.indicadores`, com `valor_local`, `mediana_municipal`, `diferenca` (ponto menos mediana), `posicao` e `explicacao`. As medianas vêm de `data/municipios_estatisticas.csv`, identificadas pelo código IBGE. Os valores locais são amostrados diretamente dos três GeoTIFFs. A comparação não usa percentuais de diferença para o pH nem identifica riscos apenas pela posição em relação à mediana.

Para experimentar, use o botão **Exemplo em Amargosa**. A coordenada é apenas um ponto de teste dentro do município, não a localização de uma propriedade real.
