# North Star Metric e funil

## North Star Metric (proposta)
**Visitantes por semana que interagem com o tour e depois clicam no WhatsApp.**
Une valor percebido (usar o tour) e intenção comercial (chamar). Limitação: clique não garante conversa nem venda.

## Funil
| Etapa | Evento no PostHog (nome real) | Visitantes únicos | Conversão da etapa |
|---|---|---|---|
| 1. Visitou o site | Pageview | ~34 | 100% |
| 2. Interagiu com o tour | tour_360_interacao | 5 | 14,7% (vs. etapa 1) |
| 3. Clicou no WhatsApp / CTA | cta_demonstracao_click | 3 | 60,0% (vs. etapa 2) / 8,82% (total) |

Ramo paralelo: visita > abriu o chat > enviou pergunta > clicou no WhatsApp.

**Período analisado:** Last 30 days (até 28/12/2026)

## O que já se sabe
A política de privacidade do site informa que o PostHog registra página vista, clique no WhatsApp, abertura do chat, envio de pergunta e interação com o tour. Não há gravação de sessão nem captura automática de cliques, e o sinal Do Not Track é respeitado.

## Diagnóstico
- **Maior queda:** da etapa 1 para a 2 (~29 visitantes / 85,3% de perda), indicando baixa ativação inicial do tour ou fricção antes da interação.
- **Hipótese de causa:** o visitante chega sem contexto visual imediato do tour ou o CTA/preview não destaca o valor antes de rolar; já entre quem testa o tour, a intenção é alta (60,0% até `cta_demonstracao_click`, mediana de 51m 45s).
- **Como testar:** rodar teste A/B de headline/preview do tour e conferir se há eventos paralelos de chat ou outros botões de WhatsApp (ex.: vendas/unidade) para não subcontar conversões.
- **Ressalvas:** amostra muito pequena (~34 usuários), provável inclusão de acessos internos/testes próprios no `Default project` e ausência de filtro explícito de usuários internos confirmado na captura.
Preenche funil PostHog com dados dos últimos 30 dias
