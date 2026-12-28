# SDD (Spec-Driven Development) — Abertura Guiada e Guardrails do Chat (TRMTECH)

> Rascunho técnico de especificação para orientar a implementação e os testes. Ajustar conforme retorno de vendas e rodada de evals.

## 1. Objetivo
Especificar o comportamento esperado da interface de abertura do Tour 360° e dos guardrails do chat Gemini para reduzir a perda entre `Pageview` e `tour_360_interacao` e evitar respostas alucinadas.

## 2. Requisitos funcionais
- **RF01 — Preview e CTA na primeira dobra:** exibir acesso direto ao Tour 360° acima da dobra com contexto visual da torre/unidade.
- **RF02 — Respostas verificadas no chat:** responder dúvidas sobre prazo de implantação e requisitos de 3D apenas com informações confirmadas.
- **RF03 — Fallback comercial:** quando questionado sobre preço exato, desconto ou lista de clientes não confirmada, o chat deve recusar inventar dados e direcionar para o WhatsApp comercial.

## 3. Requisitos não funcionais e privacidade
- **RNF01 — Performance:** não degradar o carregamento inicial da página ao exibir o preview do tour.
- **RNF02 — Privacidade:** respeitar o sinal *Do Not Track* e não enviar dados pessoais sensíveis para logs de avaliação.

## 4. Eventos de telemetria (PostHog)
- `Pageview` (já existente)
- `tour_360_interacao` (já existente)
- `cta_demonstracao_click` (já existente)
- *A confirmar com a equipa:* eventos de abertura do chat e cliques em botões secundários de WhatsApp.

## 5. Critérios de aceite
- O utilizador consegue iniciar o Tour 360° em até 1 clique na primeira dobra.
- 100% dos cenários críticos de preço/alucinação em `dataset-evals.csv` sem invenção de dados.
