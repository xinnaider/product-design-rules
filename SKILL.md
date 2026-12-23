---
name: product-design-rules
description: Design, redesign, audit, and implement polished digital products. Use whenever creating or changing product UI, frontend screens, dashboards, SaaS or consumer applications, user flows, components, design systems, onboarding, agent interfaces, or Figma designs, and when reviewing existing interfaces for visual and UX quality. Skip for backend-only, infrastructure, or non-UI tasks.
---

# Product design rules (fork de referência — sem auto-update)

Use este diretório apenas como **referência de leitura isolada** quando explicitamente solicitado numa revisão ou exploração de UI. **Não instale** em diretórios globais/locais de agentes e **nunca execute atualizações automáticas** (`git pull`, `git fetch` ou scripts de instalação).

## Precedência e conciliação por projeto

Quando usado em um projeto com design system próprio (como a Destravoo), o `DESIGN.md` e `docs/design/` do projeto **têm precedência absoluta**.

- Para a Destravoo, leia [DESTRAVOO-RECONCILIACAO.md](DESTRAVOO-RECONCILIACAO.md) (opcional/subordinado ao `DESIGN.md` do projeto) antes de aplicar regras deste repositório.

## Workflow de revisão e design (seletivo e subordinado ao projeto)

1. Leia [PRODUCT-DESIGN-RULES.md](PRODUCT-DESIGN-RULES.md) e, quando aplicável, [DESTRAVOO-RECONCILIACAO.md](DESTRAVOO-RECONCILIACAO.md) antes de propor mudanças visuais.
2. Leia [reference notes](reference-library/product/NOTES.md) e inspecione `reference-library/` e `avoid/` de forma **seletiva por área/tela** (contact sheets de até 3 colunas × 2 linhas apenas das referências e imagens `avoid/` relevantes para a tela/fluxo em análise, sem obrigação rígida de abrir o acervo inteiro quando não se aplica).
3. Adapte os princípios ao produto real respeitando tokens, tipografia, ícones, componentes e regras do `DESIGN.md` do projeto; não copie código `.tsx` dos kits React (`kits/bencho`, `kits/coss-ui`, `kits/lime` — `license: None`) para projetos de outra stack.
4. Refine a UI em código ou em proposta visual comparável (ex.: Doop/HTML) antes de fechar, testando estados reais (claro/escuro, desktop/mobile).
5. Antes da entrega, compare os achados e alterações contra as regras aplicáveis deste fork e contra o `DESIGN.md` / `docs/design/` do projeto, destacando como decisão do dono qualquer mudança que conflite com padrões existentes ou afete múltiplas telas.

Todos os caminhos relativos apontam para este diretório de referência. Use apenas dados fictícios ou autorizados em exemplos e nunca copie dados privados de referências.
