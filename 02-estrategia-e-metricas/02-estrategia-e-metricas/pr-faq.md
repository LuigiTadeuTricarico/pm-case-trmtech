# PR/FAQ — Melhoria de Ativação e Qualificação na TRMTECH

> Nota: rascunho inicial para revisão e ajuste após entrevistas/objeções reais de vendas e rodada completa do AI Evals.

## Press Release (Working Backwards)
**TRMTECH lança abertura guiada do Tour 360° e qualificação comercial para acelerar conversas com construtoras**

Construtoras e incorporadoras que avaliam lançamentos residenciais verticais passam agora a visualizar o valor do tour interativo logo na primeira dobra e a receber respostas verificadas sobre prazo, requisitos de 3D e atendimento antes do encaminhamento para o WhatsApp. O objetivo é reduzir a perda inicial entre visita e interação no tour (hoje em 85,3% na amostra de ~34 visitantes do PostHog, com 60,0% de conversão para o CTA entre quem interage) e elevar a qualidade dos leads comerciais.

## FAQ — Perguntas internas e de clientes

### Para quem é esta melhoria?
Para construtoras e incorporadoras (especialmente pequenas e médias com lançamento vertical) e para o time comercial/marketing da TRMTECH que precisa filtrar curiosidade de intenção real.

### Por que agora?
Os dados do PostHog (Last 30 days, sujeitos a testes internos e amostra pequena) mostram gargalo na ativação inicial (`Pageview` -> `tour_360_interacao`), enquanto o guia do desafio exige clareza de proposta e guardrails no chat antes de escalar aquisição.

### Qual é a objeção mais dura?
"Não temos 3D pronto" ou "vai demorar demais para subir". A comunicação e o fluxo devem deixar explícito o que é necessário no início e quando encaminhar para proposta humana via WhatsApp, sem prometer prazos ou preços não confirmados.

### O que fica fora desta primeira versão?
- Integrações complexas de ERP/CRM antes de validar o funil.
- Regras de precificação fechadas no chat sem tabela oficial aprovada.
- Gravação de sessão ou alterações de privacidade que contrariem o sinal Do Not Track.

### Como vamos medir o sucesso?
- North Star Metric: visitantes por semana que interagem com o tour (`tour_360_interacao`) e avançam para o WhatsApp/demonstração.
- Qualidade do chat: taxa de respostas nota 2 (0–2) em `dataset-evals.csv`, com zero alucinações em clientes e preços.
