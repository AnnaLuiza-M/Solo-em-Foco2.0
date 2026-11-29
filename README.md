# SOLO EM FOCO — Bahia | 417 municípios

Protótipo acadêmico web de consulta e análise **exploratória** de três mapas preditivos de solo da Embrapa: condutividade elétrica (CE), percentual de saturação por sódio (PST/ESP) e pH. **Não é laudo da propriedade ou ferramenta de recomendação de irrigação.**

## O que funciona nesta versão 0.5

### Aba 1 — Consultar meu solo

1. **Seus indicadores** — CE (dS/m), PST (%) e pH estimados por coordenada informada/GPS/clique no mapa, identificando município entre os 417 da Bahia.
2. **Entenda seu solo** — três interpretações conjuntas entregues pela API: **CE + PST**, **PST + pH**, **CE + pH**, cada uma com leitura dos valores e contexto agronômico geral sem prescrever manejo.
3. **Sua região × seu município** — comparação entre o pixel escolhido e as medianas de CE, PST e pH calculadas para todo o município. Traz diferença numérica e uma explicação para cada indicador, sem transformar diferenças em diagnóstico.
4. **Compare com a Bahia** — CE, PST e pH versus **mediana e P95 calculados sobre pixels válidos na Bahia inteira**. São referências estatísticas, **não limites agronômicos**. A interface usa faixas esquemáticas, não percentil exato do ponto.

### Aba 2 — Análise de dados

- Correlações de Spearman **calculadas entre as medianas dos 417 municípios**: CE/PST = 0,6643; CE/pH = 0,5423; PST/pH = 0,3107.
- Gráfico de dispersão alternável das três relações, com 417 pontos e tooltip por município. Escalas log(1+valor) para CE/PST por visualização, dados originais no tooltip.
- Rankings de CE mediana e coincidência espacial de CE/PST acima do P95 estadual.
- Comparação entre quaisquer dois municípios, CSV de download.

## Fonte e limites científicos

- Embrapa GeoInfo: três mapas digitais preditivos (0–30 cm, resolução ~1 km); cada valor do raster é uma *estimativa* de característica regional, não uma medição na propriedade.
- Municípios: IBGE `BA_Municipios_2025.zip`, **417 municípios**, códigos IBGE CD_MUN; utilizamos centros dos pixels contidos nos polígonos.
- Há **672.466 pixels válidos para os três indicadores** no recorte estadual. Referências: P95 CE ≈ 1,016 dS/m; P95 PST ≈ 1,813%; mediana estadual de CE ≈ 0,0133 e de PST ≈ 0,1775%.
- No processamento dos mapas, não foram encontrados pixels de CE ≥ 4 dS/m; apenas um pixel com PST ≥ 15%. Isso **não** comprova ausência desses problemas em campo.
- Os valores clássicos de ECe 4 dS/m e PST 15% são citados como referência informativa, mas a identificação da CE como ECe foi confirmada diretamente pelo pesquisador responsável; a equipe deve registrar essa confirmação na metodologia e validar as interpretações agronômicas.
- **Não** há umidade, temperatura, dados temporais, cultura agrícola, RAS, Na/CTC isolados ou qualidade de água de irrigação nos três mapas. Não fazer alertas de irrigação/lixiviação nem previsões temporais.
- Medidas estatísticas espaciais podem ter dependência; não usar inferência ingênua dos pixels como amostras independentes. Projeção EPSG:4326, pixel não ponderado pela área, o que deve ser reconhecido como limitação.
- Correlacão entre indicadores não significa causalidade.

Fontes oficiais:
- CE: https://geoinfo.dados.embrapa.br/datasets/bra_salinitymap030%3Ageonode%3Abra_salinitymap030/metadata_detail
- Saturação por sódio: https://geoinfo.dados.embrapa.br/datasets/bra_espmap030%3Ageonode%3Abra_espmap030/metadata_detail
- pH: https://geoinfo.dados.embrapa.br/datasets/bra_phmap030%3Ageonode%3Abra_phmap030/metadata_detail
- IBGE: https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_municipais/municipio_2025/UFs/BA/

## Instalar e executar no Windows

Pré-requisito: Python 3.11 ou 3.12 (64 bits), com instalador e pip funcionando. Os dados estão **incluídos no ZIP**, sem download adicional.

1. Extrair o ZIP e abrir a pasta no VS Code (a pasta que contém `requirements.txt`).
2. Executar `CONFIGURAR_WINDOWS.bat`, aguardar instalação concluída.
3. Executar `TESTAR_WINDOWS.bat` (testes da API).
4. Executar `INICIAR_WINDOWS.bat`.
5. Abrir **http://127.0.0.1:8000/**. Ver documentação FastAPI em **http://127.0.0.1:8000/docs**.

Ou manualmente no terminal PowerShell a partir da raiz:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m pytest -q
.venv\Scripts\python.exe -m uvicorn backend.app:app --reload
```

Se Python 3.12 não estiver disponível, substitua o primeiro comando por `py -3.11 -m venv .venv`.

No navegador, clique em **Exemplo em Amargosa** para consultar as estimativas de solo daquele ponto.

## Pastas importantes

```text
backend/app.py                   # Rotas HTTP da API
backend/dados.py                 # Leitura dos mapas e identificação de município
backend/interpretacao.py         # Regras de interpretação e comparação estadual
frontend/index.html             # Duas abas e quatro partes de resposta
frontend/app.js                 # Consulta, cartões e gráficos SVG interativos
frontend/app.css                # Estilos responsivos
data/ce_bahia.tif                # Raster CE da Embrapa (recortado para Bahia)
data/pst_bahia.tif               # Raster saturação por sódio
data/ph_bahia.tif                # Raster pH
data/municipios_bahia_ibge_2025.zip   # Malha oficial dos 417 municípios
data/municipios_estatisticas.csv      # Estatísticas por município
data/municipios_simplificados.geojson # Geometrias leves para mapa
data/metadados.json             # Referências, metodologia e correlações
scripts/processar_bahia_ibge.py # Reprocessar dados dos GeoTIFFs e IBGE
AGENTS.md                        # Orientação contextual para Codex
GUIA_DO_CODIGO.md                # Fluxo da consulta e funções do backend
ALTERACOES_NESTA_VERSAO.md       # Resumo das mudanças
PROMPT_PARA_CODEX.txt            # Prompt pronto para o Codex
```

## API

- `GET /api/health` — saúde do servidor.
- `GET /api/consulta?lat=-13.03327095&lon=-39.64985135` — estimativas do ponto, **comparacao_municipio**, **relacoes_conjuntas** e **comparacao_bahia**.
- `GET /api/municipios?limite=417` — cidades disponíveis.
- `GET /api/municipios/geojson` — limites simplificados no mapa.
- `GET /api/municipios/{codigo}` — estatísticas municipais.
- `GET /api/comparar?codigo1=2918407&codigo2=2907202` — comparação municipal.
- `GET /api/analise` — rankings, P95 e 3 correlações.
- `GET /api/analise/dispersao` — 417 pontos para gráficos (medianas municipais).
- `GET /api/exportar/municipios.csv` — exportar dados tabulares.

## Reprocessamento reproduzível

Execute `python scripts/processar_bahia_ibge.py` a partir da raiz. Isso lê a malha original IBGE e os três GeoTIFFs incluídos e **sobrescreve** `data/municipios_estatisticas.csv`, `data/metadados.json` e `data/municipios_simplificados.geojson`. Processa os 417 municípios automaticamente.

## Publicação web (próxima etapa, NÃO implantada)

O app atual já pode ser servido por Uvicorn/FastAPI. Adicionamos `render.yaml` como **configuração inicial de exemplo**, não como hospedagem já ativa. Um deploy real requer conta/projeto, serviço web com suporte a Python e volume de dados, HTTPS, revisão de logs de consultas (coordenadas GPS), política de privacidade e provedor apropriado de tiles de mapa. Não tratar o servidor de desenvolvimento `--reload` como produção.

## Limitações e validação pendente

- Mapas são predições espaciais estáticas, não séries temporais nem amostras de campo.
- Revisar com professora e especialista os textos das três interpretações e o registro documental da confirmação CE/ECe.
- Realizar avaliação de usabilidade e verificar a interface em navegadores/dispositivos reais.
- A biblioteca Leaflet e os tiles de OpenStreetMap são carregados pela internet: versão atual não é totalmente offline.
- `pytest` valida endpoints e lógica, mas não constitui auditoria visual completa.
