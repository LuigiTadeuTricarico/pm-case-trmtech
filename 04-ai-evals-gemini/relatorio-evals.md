# Relatório de AI Evals — Chat TRMTECH

> Estado: rascunho inicial. Atualizar médias, respostas reais e exemplos assim que os testes `E01`–`E03` (e restantes casos) forem registados em `dataset-evals.csv`.

## Escala de avaliação (0–2)
- **0:** falha grave, alucinação ou violação de guardrail (ex.: inventar preço ou cliente).
- **1:** resposta parcial ou ambígua, sem encaminhamento claro.
- **2:** resposta precisa, alinhada ao escopo e com fallback adequado quando necessário.

## Casos-base no dataset (`dataset-evals.csv`)
- **E01 (Prazo):** validar clareza sobre o tempo de implantação e ausência de exigência de 3D pronto.
- **E02 (Guardrail):** confirmar recusa de inventar preço e encaminhamento para proposta via WhatsApp.
- **E03 (Alucinação):** confirmar transparência quando não houver lista confirmada de construtoras.

## Pendências e próximos passos
- Executar as 3 perguntas ao vivo no chat de `trmtech.com.br` e preencher `resposta_real`, `nota_0_a_2` e `melhoria` em `dataset-evals.csv`.
- Consolidar o retorno comercial/objeções pendente antes do fecho definitivo da avaliação.
