# Conciliação `product-design-rules` × `DESIGN.md` (Destravoo)

> **Precedência:** este documento é **opcional e subordinado** ao `DESIGN.md`, `docs/design/` e `/catalog` do repositório da Destravoo (`xinnaider/destravoo`). Em qualquer conflito, o `DESIGN.md` da Destravoo e as decisões explícitas do dono vencem.
>
> **Origem fixada (sem auto-update):** fork `xinnaider/product-design-rules` baseado em `smmd999/product-design-rules` @ `9fb33d6ae0517364027daaaa69c8687cc9a31554`.

---

## 1. Ícones e fontes — sem conflito real

- A Destravoo **já** usa `@phosphor-icons/vue` + `@iconify-json/hugeicons` e a tipografia `Plus Jakarta Sans` / `Inter` / `Caveat` (não usa Lucide/Heroicons nem Instrument Serif).
- Não substituir o sistema de ícones nem a escala tipográfica existente do projeto.

## 2. Avatares de iniciais (`PRODUCT-DESIGN-RULES.md` §5.1)

- A regra §5.1 ("Never use generic initials avatars") **não se sobrepõe** ao padrão oficial da Destravoo.
- **Padrão oficial mantido:** `ui/Avatar` da Destravoo (`docs/design/painel.md`, `#451`) permanece como componente oficial de avatar de iniciais.
- **Alternativa experimental:** o estilo `dither-avatar` (`reference-library/avatar/dither-avatar.png`) só pode entrar como alternativa experimental se o dono pedir explicitamente.

## 3. Caixa alta / eyebrow (`PRODUCT-DESIGN-RULES.md` §2.2)

- A regra §2.2 ("Never use all caps, muted, eyebrow text") respeita o `DESIGN.md` e `docs/design/acessibilidade.md` da Destravoo (`--fs-xs` = 12 px, contraste WCAG AA).
- Trocar os rótulos `uppercase` existentes na sidebar, command palette, popovers e landing — especificamente `.sh-nav-label`, `.sh-classes__label`, `.sh-m-label`, `.ds-command__group`, `.lm-pop__label`, `.ds-news__date` e `.sim-fixed__eyebrow` — entra apenas como **sugestão para o dono aprovar**, nunca como bloqueio automático nem alteração silenciosa.
- Como essa mudança reflete em múltiplas telas, deve ser classificada como **`CRÍTICO` + `[PADRÃO GLOBAL]`** para revisão explícita do dono.

## 4. Workflow seletivo e controle de cota

- Remove-se a imposição rígida de "seguir todas as regras sem flexibilizar" e a obrigação de inspecionar 15+ referências e todas as 25 imagens `avoid/` em toda tarefa.
- A leitura de `reference-library/` e `avoid/` é **seletiva por área/tela**: monte contact sheets (até 3 colunas × 2 linhas) apenas das referências e imagens `avoid/` pertinentes à tela ou fluxo em revisão.
- A revisão final é sempre subordinada ao `DESIGN.md`, `docs/design/` e `/catalog` da Destravoo.

## 5. Licença e stack (`kits/` com `license: None`)

- Os kits incluídos em `kits/` (`bencho`, `coss-ui`, `lime`) são em React/TSX e o repositório upstream declara `license: None`.
- **Proibido copiar código `.tsx`, estilos ou assets dos kits** para o repositório Vue 3 da Destravoo.
- Utilize apenas as regras de design, princípios de composição e referências visuais (`PRODUCT-DESIGN-RULES.md`, `avoid/` e `reference-library/`) para orientar auditorias e melhorias nativas no design system Vue 3 da Destravoo.

## 6. Regra de impacto multi-tela

- Qualquer ajuste de UI sugerido a partir deste fork que reflita em mais de uma tela (tokens, componentes de `components/ui/`, shell, padrões de foco/contraste/tipografia/espaçamento) deve ser marcado como **`CRÍTICO` + `[PADRÃO GLOBAL]`** e submetido à aprovação explícita do dono antes de ser adotado como padrão definitivo.
