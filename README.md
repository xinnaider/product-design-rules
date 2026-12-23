# Product design for agents

These instructions are for AI agents that design or redesign products.

They help coding agents make good designs, even without design taste. The skill includes [the rules](PRODUCT-DESIGN-RULES.md), visual references, patterns to avoid, component kits and a final visual review.

## Uso neste fork (`xinnaider/product-design-rules`)

Este fork foi criado a partir de `smmd999/product-design-rules` no commit base `9fb33d6ae0517364027daaaa69c8687cc9a31554` para uso exclusivo como **referência de leitura isolada** (sem instalação em diretórios globais/locais de agentes e sem execução de `scripts/sync-codex.sh`).

- **Auto-update removido:** não há verificação diária nem pull/fetch automático. Qualquer sincronização futura com upstream é estritamente manual e revisada.
- **Conciliação com a Destravoo:** veja [DESTRAVOO-RECONCILIACAO.md](DESTRAVOO-RECONCILIACAO.md) para regras de precedência com `DESIGN.md` e `docs/design/` da Destravoo.
- **Kits terceiros (`license: None`):** não copie código `.tsx` de `kits/` (`bencho`, `coss-ui`, `lime`) para o repositório da Destravoo (Vue 3); utilize apenas princípios, regras e referências visuais (`avoid/` e `reference-library/`).

## Usage

Consulte [SKILL.md](SKILL.md), [PRODUCT-DESIGN-RULES.md](PRODUCT-DESIGN-RULES.md) e [DESTRAVOO-RECONCILIACAO.md](DESTRAVOO-RECONCILIACAO.md) sob demanda ao revisar telas ou fluxos. A inspeção de `reference-library/` e `avoid/` é seletiva por área/tela, sempre subordinada ao `DESIGN.md` do projeto.

The screenshots are design-study references, not assets to copy into a product. Component kits are third-party resources; use them under their upstream terms and check licenses before redistributing them.

## Examples

Each redesign started with one prompt: **“Redesign this product.”** No other design direction was given.

### Sumble

<table>
  <tr><th width="50%">Before</th><th width="50%">After</th></tr>
  <tr>
    <td><img src="examples/sumble/before.png" alt="Sumble before redesign" width="100%"></td>
    <td><img src="examples/sumble/after.png" alt="Sumble after redesign" width="100%"></td>
  </tr>
</table>

### Julius

<table>
  <tr><th width="50%">Before</th><th width="50%">After</th></tr>
  <tr>
    <td><img src="examples/julius/before.png" alt="Julius before redesign" width="100%"></td>
    <td><img src="examples/julius/after.png" alt="Julius after redesign" width="100%"></td>
  </tr>
</table>

### QuizGecko

<table>
  <tr><th width="50%">Before</th><th width="50%">After</th></tr>
  <tr>
    <td><img src="examples/quizgecko/before.png" alt="QuizGecko before redesign" width="100%"></td>
    <td><img src="examples/quizgecko/after.png" alt="QuizGecko after redesign" width="100%"></td>
  </tr>
</table>

Want me to adapt this workflow to your own product? [See my work](https://sarmad.design/results).
