# Status da fusão — Cruz Agenda

## Decisão de produto

- Nome comercial final: **Cruz Agenda**
- Base visual/comercial: **agendav1**
- Base funcional SaaS/auth/booking: **agendav2**
- Base de gestão financeira/equipe/comissões: **cruzagenda**

## Estratégia técnica

A fusão deve ser feita em fases para evitar quebrar build, banco e rotas:

1. Fundação: package, schema Prisma unificado, seed, env e design tokens.
2. Landing page: trazer o visual comercial da AGENDAV1 para a marca Cruz Agenda.
3. Painel interno: dashboard, calendário, clientes, serviços, equipe e financeiro.
4. Booking público: /book/[slug] com serviço, data, horário e confirmação.
5. Recursos vendáveis: compartilhar link/QR, WhatsApp, billing/Stripe demo e notificações.
6. Validação: lint, TypeScript, build e testes das rotas principais.

## Primeiro pacote gerado

Foi criada localmente uma primeira base unificada com:

- landing page comercial;
- dashboard;
- calendário;
- clientes;
- serviços;
- equipe;
- financeiro;
- disponibilidade;
- compartilhar link;
- configurações;
- página pública de agendamento;
- APIs demo;
- schema Prisma multi-tenant;
- seed demo do Studio Bella.

## Observação

A base inicial usa dados demo na interface para acelerar a validação visual. A próxima fase é trocar as APIs demo por Prisma real usando `requireProfile()` e `tenantId`, conforme o prompt de fusão.
