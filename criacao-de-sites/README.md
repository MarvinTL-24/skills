# Central de Skills — Criação de Sites

Pasta única, visível e editável reunindo todas as skills de criação de sites que estavam espalhadas em `G:\skills\skills\`.
Os arquivos foram **movidos** (sem duplicatas nos diretórios antigos).

## 1. Fluxo recomendado (da ideia ao deploy)

| Etapa | Skill | Pasta | Para que serve |
| --- | --- | --- | --- |
| 1. Planejamento | `explore-unknowns` | [`explore-unknowns/SKILL.md`](explore-unknowns/SKILL.md) | Levanta requisitos, decisões de UI e opções antes de codar |
| 1. Planejamento | `write-spec` | [`write-spec/SKILL.md`](write-spec/SKILL.md) | Transforma decisões em especificação técnica clara |
| 2. Design Visual | `design-with-images` | [`design-with-images/SKILL.md`](design-with-images/SKILL.md) | Explora direções visuais com mockups e implementa fiel ao aprovado |
| 2. Design Visual | `xiaohei-illustrations` | [`xiaohei-illustrations/SKILL.md`](xiaohei-illustrations/SKILL.md) | Ilustrações e gráficos para páginas e seções |
| 2. Design Visual | `isometric-motion` | [`isometric-motion/SKILL.md`](isometric-motion/SKILL.md) | Elementos e animações isométricas para interfaces |
| 3. Páginas & SEO | `marketing-pages` | [`marketing-pages/SKILL.md`](marketing-pages/SKILL.md) | Regras de landing pages, SEO, sitemap, `robots.txt` e conversão |
| 4. Revisão Visual | `compare-screenshots` | [`compare-screenshots/SKILL.md`](compare-screenshots/SKILL.md) | Compara captura real vs. referência aprovada (layout, margens, métricas) |
| 4. Revisão Visual | `screenshot-critique` | [`screenshot-critique/SKILL.md`](screenshot-critique/SKILL.md) | Revisão visual independente para caçar defeitos que passam despercebidos |
| 4. Revisão Visual | `preview-shots` | [`preview-shots/SKILL.md`](preview-shots/SKILL.md) | Organiza capturas para revisão (nota: script original focado em macOS) |
| 5. Qualidade & Deploy | `audit-performance` | [`audit-performance/SKILL.md`](audit-performance/SKILL.md) | Auditoria de performance, carregamento e peso de JS/CSS |
| 5. Qualidade & Deploy | `code-review` | [`code-review/SKILL.md`](code-review/SKILL.md) | Revisão técnica do código antes de publicar |

> As 4 skills visuais (`design-with-images`, `compare-screenshots`, `screenshot-critique`, `preview-shots`) foram mantidas como pastas irmãs para preservar todos os links relativos internos (`../compare-screenshots/...`).

## 2. Projetos e templates de sites já existentes em `G:\`

Estes projetos **não foram movidos** para não quebrar caminhos, builds ou dependências (`node_modules`), mas funcionam como base direta:

- **`G:\Template site negocio local\site-template`** — Template Astro + Keystatic + SEO local (`home.json`, `services`, `sobre.astro`, `contato.astro`, `robots.txt.ts`).
- **`G:\site\Trabalho`** — App web em Vite + React + TypeScript + Firebase (`firestore.rules`, `functions`, `schema.sql`).
- **`G:\site\Lotus`** — Site HTML estático interativo (`index.html`, `fase2.html`, `assets/`).
- **`G:\estilo`** — Protótipo HTML (`index.html`, `editor.html`).
- **`G:\Norma\estrutura.html`** — Estrutura HTML de referência.

## 3. Como editar e usar

- **Adicionar nova skill:** crie uma subpasta `<nome-da-skill>/SKILL.md` aqui dentro e adicione a linha na tabela acima.
- **Usar com agentes de código:** aponte o agente para `G:\skills\criacao-de-sites` ou abra o arquivo [`SKILL.md`](SKILL.md) (orquestrador principal).
- **Observação sobre `G:\.gemini\skills`:** o arquivo `G:\.agents\skills.json` aponta para `.gemini/skills`, mas o acesso automático à pasta `G:\.gemini` é bloqueado pelo sistema por segurança. Se você tiver alguma skill extra de sites dentro de `G:\.gemini\skills`, basta movê-la manualmente para esta pasta.
