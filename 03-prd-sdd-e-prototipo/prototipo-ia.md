# Protótipo de IA — Fluxo de Abertura e Guardrails do Chat (TRMTECH)

> Rascunho para validação rápida; ajustar após a rodada ao vivo em `dataset-evals.csv` e o retorno comercial.

## 1. Cenário de abertura (primeira dobra)
- **Objetivo:** reduzir a perda inicial entre `Pageview` e `tour_360_interacao`.
- **Componente:** cartão de pré-visualização com botão direto para o Tour 360° e atalho opcional para tirar dúvidas no chat.

## 2. Prompts e respostas de referência (guardrails)
- **Prazo e requisitos de 3D:** responder com o prazo confirmado (até 30 dias; 45 dias em projetos maiores, sem exigir 3D pronto) e esclarecer o que falta validar com a equipa.
- **Preço / proposta:** não inventar valores; explicar que o orçamento depende do escopo da torre/unidades e encaminhar para o WhatsApp comercial.
- **Clientes / cases:** não inventar nomes de construtoras; declarar transparência quando a lista não estiver confirmada e oferecer demonstração guiada.

## 3. Fluxo de fallback e registo
- Se a confiança for baixa ou houver pedido de proposta formal: exibir CTA para WhatsApp comercial.
- Registar no `dataset-evals.csv` a pergunta, a resposta real, a nota (`0–2`) e a melhoria necessária.
