# Comece aqui — Solo em Foco (Bahia 417)

Esta versão inclui a comparação entre **um ponto no mapa e as medianas de seu município**, além das interpretações conjuntas, da referência estadual e do módulo de análise estatística.

## Passos no Windows

1. Extraia este ZIP em uma pasta fácil de encontrar (ex.: `Documentos\SoloEmFoco`).
2. No VS Code, escolha **Arquivo > Abrir Pasta** e selecione essa pasta.
3. Leia ou apresente ao Codex `AGENTS.md` e `PROMPT_PARA_CODEX.txt`.
4. Rode `CONFIGURAR_WINDOWS.bat` para criar `.venv` e instalar dependências.
5. Rode `TESTAR_WINDOWS.bat`. Resultado esperado: **24 testes aprovados nesta versão**.
6. Rode `INICIAR_WINDOWS.bat`.
7. Abra **http://127.0.0.1:8000** e clique em **Exemplo em Amargosa**.
8. Confira as quatro partes: **Seus indicadores**, **Entenda seu solo**, **Sua região e seu município** e **Compare com a Bahia**. Depois abra **Análise de dados** para ver gráfico, correlações e comparação municipal.

## Caso o Codex assuma a configuração

Copie o texto integral de `PROMPT_PARA_CODEX.txt` e cole no painel Codex, com a pasta já aberta no VS Code. O Codex deverá usar os dados locais e executar os testes antes de editar código.

## Atenção

- Recorte: **417 municípios da Bahia**, não 287 do semiárido.
- O CSV de estatísticas e os três GeoTIFFs já estão dentro do projeto.
- O site está **local**, ainda não foi publicado. A configuração `render.yaml` é só um ponto de partida de publicação.
- CE, PST e pH são **valores estimados**; não representam laudo de um agricultor. P95 não é classificação de risco.
