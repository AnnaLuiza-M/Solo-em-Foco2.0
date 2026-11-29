# Orientações do projeto Solo em Foco

Este repositório é o protótipo do TCC de Engenharia de Software. A área de estudo é o estado da Bahia, com 417 municípios. O site usa mapas estimados da Embrapa para CE, PST e pH.

## Antes de alterar

Leia `COMECE_AQUI.md`, `README.md` e `GUIA_DO_CODIGO.md`. Execute os testes:

```
python -m pytest -q
```

## Organização

- `backend/app.py`: rotas da API e retorno de dados ao frontend.
- `backend/dados.py`: carrega os arquivos, busca município e lê os rasters.
- `backend/interpretacao.py`: interpreta os indicadores e faz as comparações com o município e com a Bahia.
- `scripts/processar_bahia_ibge.py`: gera as estatísticas a partir dos GeoTIFFs e da malha do IBGE.
- `frontend/`: páginas, estilos e gráficos.
- `tests/test_api.py`: testes básicos das respostas da API.

## Como manter o código

- Preferir funções pequenas e variáveis com nomes que descrevam o dado ou a operação.
- No backend e no processamento de dados, usar português nos nomes novos quando fizer sentido. Não renomear campos JSON já consumidos pelo frontend sem atualizar a interface e os testes.
- Evitar comentários que apenas repetem a linha seguinte; comentar cálculos ou decisões que não sejam óbvios.
- Não incluir dependências ou arquiteturas novas sem necessidade. O projeto precisa ser compreensível para a equipe.
- Não alterar números nos CSVs ou metadados manualmente. Se precisar atualizá-los, executar o script de processamento e conferir os resultados.
- Após mudanças, executar testes e checar os endpoints e a interface. Não remover um teste para esconder erro.

## Cuidados com os dados

- A CE dos mapas é tratada como ECe conforme confirmação direta do pesquisador; registrar a fonte da confirmação na metodologia.
- CE, PST e pH são estimativas de mapas de solo, não resultados de laboratório da propriedade.
- P95 é referência estatística e não determina risco de salinização ou sodificação.
- Os limites informativos de CE 4 dS/m e PST 15% dependem de validação científica e metodológica.
- A base não inclui umidade, temperatura, qualidade da água ou série temporal. Não criar previsões nem recomendações de irrigação usando somente esses mapas.
- As correlações são feitas entre medianas municipais. Não representam causalidade.

## Hospedagem

A publicação ainda não foi realizada. `render.yaml` é somente um arquivo de configuração inicial. Antes de publicar, revisar segurança, URLs de mapas, HTTPS, política de privacidade e uso de localização do usuário. Não colocar credenciais ou dados pessoais em arquivos do projeto.

## Consulta por localização e município

`/api/consulta` contém o novo campo `comparacao_municipio`. Ele compara o pixel consultado com `ce_mediana`, `pst_mediana` e `ph_mediana` do CSV já existente. Não recalcular estatísticas municipais em cada requisição. A diferença de pH é em unidades de pH, não em porcentagem.
