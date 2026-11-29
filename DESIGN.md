---
version: alpha
name: Checklist Operacional D&D
description: Interface operacional para rotinas de loja. Fundo branco, superfícies neutras, uma cor de ação (Paper Hearts) e um apoio institucional turquesa. Estados de tarefa sempre com texto e ícone. Os valores abaixo são os usados em src/app/theme.css, src/app/globals.css e tailwind.config.ts.

colors:
  # Primitivos: escala neutra
  gray-0: "#FFFFFF"
  gray-50: "#FAFAFA"
  gray-100: "#F5F5F5"
  gray-200: "#E5E5E5"
  gray-300: "#D4D4D4"
  gray-400: "#A3A3A3"
  gray-500: "#737373"
  gray-600: "#525252"
  gray-700: "#404040"
  gray-800: "#262626"
  gray-900: "#171717"
  gray-950: "#0A0A0A"

  # Primitivos: ação (Paper Hearts)
  action-primary: "#CD4664"
  action-shade-10: "#B93F5A"
  action-shade-20: "#A43850"
  action-shade-30: "#903146"
  action-tint-80: "#F5DAE0"
  action-tint-90: "#FAEDF0"

  # Primitivos: apoio institucional (teal)
  teal-base: "#05918C"
  teal-text: "#06736F"
  teal-dark: "#055B58"

  # Primitivos: estados
  green-text: "#0C5132"
  green-bg: "#E3F1DF"
  amber-text: "#6B4900"
  amber-bg: "#FFF4CE"
  blue-text: "#1B4B91"
  blue-bg: "#EAF2FF"
  red-text: "#9F2124"
  red-bg: "#FFEEEE"

  # Semânticos: ação
  brand: "{colors.action-primary}"
  on-brand: "{colors.gray-0}"
  brand-hover: "{colors.action-shade-10}"
  brand-active: "{colors.action-shade-20}"
  brand-focus: "{colors.action-shade-30}"
  brand-disabled: "{colors.action-tint-80}"
  brand-disabled-text: "{colors.action-shade-20}"
  accent: "{colors.teal-base}"

  # Semânticos: superfícies e texto
  background: "{colors.gray-0}"
  surface: "{colors.gray-0}"
  surface-hover: "{colors.gray-50}"
  text: "{colors.gray-900}"
  text-muted: "{colors.gray-600}"
  border: "#EEEEEE"
  input-border: "#949494"

  # Semânticos: navegação
  navigation-primary: "{colors.teal-base}"
  navigation-text: "{colors.teal-text}"
  navigation-selected: "{colors.teal-dark}"
  sidebar-background: "#FFFFFF"
  sidebar-hover: "#DCEFF4"
  sidebar-selected: "#E0F2F1"

  # Semânticos: estados (sempre com texto ou ícone)
  status-success: "{colors.green-text}"
  status-success-bg: "{colors.green-bg}"
  status-warning: "{colors.amber-text}"
  status-warning-bg: "{colors.amber-bg}"
  status-info: "{colors.blue-text}"
  status-info-bg: "{colors.blue-bg}"
  status-danger: "{colors.red-text}"
  status-danger-bg: "{colors.red-bg}"

typography:
  # Família: Inter, carregada com next/font em src/app/layout.tsx
  font-body: "var(--font-inter), -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif"
  font-heading: "{typography.font-body}"
  # Escala: classes padrão do Tailwind, usadas no projeto
  xs:
    fontSize: 12px
    lineHeight: 16px
  sm:
    fontSize: 14px
    lineHeight: 20px
  base:
    fontSize: 16px
    lineHeight: 24px
  lg:
    fontSize: 18px
    lineHeight: 28px
  xl:
    fontSize: 20px
    lineHeight: 28px
  2xl:
    fontSize: 24px
    lineHeight: 32px
  3xl:
    fontSize: 30px
    lineHeight: 36px

rounded:
  none: 0px
  control: 8px
  card: 12px
  full: 9999px

spacing:
  # Escala padrão do Tailwind, base 4px
  0.5: 2px
  1: 4px
  2: 8px
  3: 12px
  4: 16px
  5: 20px
  6: 24px
  8: 32px
  12: 48px
  20: 80px

shadows:
  card: "0 2px 6px rgb(0 0 0 / 0.035), 0 6px 18px -8px rgb(0 0 0 / 0.07)"
  card-hover: "0 3px 9px rgb(0 0 0 / 0.045), 0 9px 24px -12px rgb(0 0 0 / 0.09)"
  control: "0 1px 0 rgb(0 0 0 / 0.08)"

motion:
  fast: 150ms
  normal: 220ms
  ease: "cubic-bezier(0.2, 0, 0, 1)"

components:
  button-primary:
    backgroundColor: "{colors.brand}"
    textColor: "{colors.on-brand}"
    typography: "{typography.sm}"
    rounded: "{rounded.full}"
    padding: 10px 16px
    minHeight: 44px
  button-primary-hover:
    backgroundColor: "{colors.brand-hover}"
    textColor: "{colors.on-brand}"
  button-primary-active:
    backgroundColor: "{colors.brand-active}"
    textColor: "{colors.on-brand}"
  button-primary-disabled:
    backgroundColor: "{colors.brand-disabled}"
    textColor: "{colors.brand-disabled-text}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.sm}"
    rounded: "{rounded.full}"
    padding: 10px 16px
    minHeight: 44px
  button-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.status-danger}"
    rounded: "{rounded.full}"
    padding: 10px 16px
    minHeight: 44px
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.sm}"
    rounded: "{rounded.control}"
    padding: 10px 12px
    minHeight: 44px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.card}"
    padding: 24px
  badge:
    typography: "{typography.xs}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  page-title:
    typography: "{typography.3xl}"
    textColor: "{colors.text}"
  sidebar:
    backgroundColor: "{colors.sidebar-background}"
    textColor: "{colors.text}"
  sidebar-item-selected:
    backgroundColor: "{colors.sidebar-selected}"
    textColor: "{colors.navigation-selected}"
---

# Design do Checklist Operacional D&D

Referência de composição: [Shopify Polaris](https://designmd.app.br/library/polaris), adaptada ao produto e à identidade D&D. Este documento segue o formato de tokens com YAML no cabeçalho: valores em `colors`, `typography`, `rounded`, `spacing`, `shadows`, `motion` e `components`. Referências como `{colors.brand}` apontam para outro token.

A identidade visual é a da marca D&D. Nenhuma cor, fonte ou proporção de outra marca faz parte deste sistema.

## Overview

A interface é operacional: gerentes e supervisores preenchem checklists, anexam fotos e acompanham status em telas densas. Por isso o design prioriza:

- fundo branco e superfícies neutras, com bordas leves;
- uma cor de ação (Paper Hearts) usada só em ações principais e em seleção;
- uma cor de apoio institucional (teal) no menu e em destaques;
- estados de tarefa sempre com texto e ícone, nunca só com cor.

## Fonte de verdade e alterações

Os valores reais ficam em três arquivos:

- **`src/app/theme.css`**: variáveis CSS. Cores em trio RGB (`205 70 100`) ou em hexadecimal, conforme o token.
- **`tailwind.config.ts`**: mapeia as variáveis para classes (`bg-brand`, `text-ink`, `border-line`, `shadow-card` etc.).
- **`src/app/globals.css`**: classes de componentes (`.btn`, `.card`, `.input`, `.badge`, `.status-*`, `.table`).

Para trocar uma cor, altere a variável em `theme.css`. Não edite cada tela. Depois rode:

```bash
npm run typecheck
npm run build
```

Para trocar a fonte, altere `--font-body` em `theme.css`. Para uma fonte própria, inclua o arquivo em `public/fonts/`, declare o `@font-face` e use o nome da família. As logos SVG são ativos de marca independentes e não mudam com a paleta.

Os tokens primitivos e semânticos estão detalhados em `docs/design-tokens.md`.

## Colors

### Primitivos

- **Neutros (gray):** escala de `gray-0` (branco) a `gray-950`. Textos, bordas e superfícies.
- **Ação (Paper Hearts):** `action-primary` (`#CD4664`) e escala de sombras (`action-shade-10` a `-90`) e tints (`action-tint-10` a `-90`).
- **Apoio (teal):** `teal-base` (`#05918C`), `teal-text` (`#06736F`), `teal-dark` (`#055B58`).
- **Estados:** verde, âmbar, azul e vermelho, cada um com cor de texto e cor de fundo.

### Semânticos

| Token | Aponta para | Uso |
| --- | --- | --- |
| `brand` | `action-primary` | Botão principal |
| `on-brand` | branco | Texto sobre ação principal |
| `brand-hover` / `brand-active` | shade-10 / shade-20 | Estados do botão principal |
| `brand-disabled` / `brand-disabled-text` | tint-80 / shade-20 | Botão desabilitado |
| `accent` | `teal-base` | Destaque institucional |
| `background` / `surface` | branco | Fundo das telas e cards |
| `surface-hover` | `gray-50` | Hover de linhas |
| `text` / `text-muted` | `gray-900` / `gray-600` | Textos |
| `border` | `#EEEEEE` | Divisórias |
| `input-border` | `#949494` | Contorno de campos |
| `navigation-primary` / `navigation-text` / `navigation-selected` | teal | Menu |
| `status-success` / `-warning` / `-info` / `-danger` (e `-bg`) | estados | Status de tarefa |

### Modo escuro

Definido em `:root[data-theme="dark"]` em `theme.css`. Redefine superfícies, textos, bordas, estados e o menu. A escala de ação não muda.

## Typography

- **Família:** Inter, carregada pelo `next/font` em `src/app/layout.tsx` com a variável `--font-inter`.
- **Escala:** classes padrão do Tailwind. Não há escala customizada.

| Token | Tamanho / altura | Uso no projeto |
| --- | --- | --- |
| `xs` | 12 / 16 | Ajudas (`.hint`), badges |
| `sm` | 14 / 20 | Botões, campos, labels e tabelas |
| `base` | 16 / 24 | Texto padrão da página |
| `lg` | 18 / 28 | Subtítulos |
| `xl` | 20 / 28 | Títulos de seção |
| `2xl` | 24 / 32 | Títulos de página (mobile) |
| `3xl` | 30 / 36 | Títulos de página (desktop) |

Pesos usados: 400 para corpo, 600 para botões e títulos (`font-semibold`), 700 para títulos de cartão (`font-bold`). Os títulos de página usam `tracking-tight`.

## Spacing e layout

- Escala padrão do Tailwind, base de **4 px**. Gaps seguem a mesma escala (`gap-2`, `gap-3`, `gap-4`).
- Espaço entre cabeçalho de página e conteúdo: `mb-6` (24 px).
- Padding interno de cartões: `24px` (`px-5 py-4` em cabeçalhos de cartão).
- **Gaps negativos:** não são usados.
- **Traço:** borda de 1 px (`border`). Não há espessuras customizadas. O foco usa anel de 2 px.

## Rounded e elevação

| Token | Valor | Uso |
| --- | --- | --- |
| `control` | 8 px | Campos, botões de tabela |
| `card` | 12 px | Cartões |
| `full` | pill | Botões (`.btn`), badges |

| Sombra | Uso |
| --- | --- |
| `card` | Cartões |
| `control` | Controles |
| `card-hover` | Definida, sem uso atual |

## Motion

- `fast` 150 ms e `normal` 220 ms, com easing `cubic-bezier(0.2, 0, 0, 1)`.
- Animações e transições são reduzidas quando o sistema pede menos movimento (`prefers-reduced-motion`).

## Components

Os componentes React estão em `src/components/ui/index.tsx`. As classes CSS estão em `src/app/globals.css`.

### Botões

- **Principal** (`.btn-primary`): fundo `brand`, texto `on-brand`, pill, altura mínima 44 px. Hover `brand-hover`, pressionado `brand-active`, desabilitado `brand-disabled`. Foco com anel duplo.
- **Secundário** (`.btn-secondary`) e **fantasma** (`.btn-ghost`): fundo `surface`, borda `border`, texto `text`.
- **Perigo** (`.btn-danger`): texto `status-danger`, borda vermelha suave.
- **Pequeno** (`.btn-sm`): mesma altura mínima de 44 px, com texto `xs`.

### Campos

- `.input`: altura mínima 44 px, cantos `control`, borda `input-border`. Foco com borda `brand` e anel `brand/20`.
- `.label`: `xs`/semibold, `mb-1.5`. `.hint`: 12 px em `text-muted`.

### Cartões e cabeçalhos

- `.card`: fundo `surface`, borda `border`, sombra `card`, cantos `card`. `.card-flat`: igual, sem sombra.
- `Card` e `CardHeader` (componentes React): cabeçalho com título, descrição, ação e ícone opcional.
- `PageHeader`: título em `3xl` (desktop) e `2xl` (mobile), com rótulo de seção opcional e ações à direita.
- `EmptyState`: ícone, título, descrição e ação.

### Estados de tarefa

Cada estado tem cor de texto, cor de fundo e borda de 20 % da cor de texto. Sempre com texto legível.

| Estado | Classe | Cor |
| --- | --- | --- |
| Concluída | `.status-success` | verde |
| Pendente, aguardando correção | `.status-warning` | âmbar |
| Em andamento | `.status-info` | azul |
| Reprovada | `.status-danger` | vermelho |
| Neutro | `.status-neutral` | cinza |

### Tabelas

- `.table-wrap` rola horizontalmente dentro do contêiner. `.table` tem largura mínima de 720 px.
- Cabeçalho em `xs`/semibold sobre `canvas` com 60 % de opacidade. Linhas com hover `surface-hover`.

### Links

- `.link`: `brand`, semibold, sublinhado com 30 % de opacidade que vira 100 % no hover.

### Menu lateral

- Classe `.app-sidebar` com cores de `sidebar-*`. Item ativo com `sidebar-selected`.
- Na tela real, o menu tem fundo branco e textos escuros. Ver o ponto 3 em "Pontos de atenção" sobre a classe `.app-sidebar`.

## Padrões de uso

- Use `brand` só em ação principal e seleção. Textos e ícones comuns ficam em `text` e `text-muted`.
- Status sempre com texto e ícone, além da cor.
- Foco visível em todos os controles, navegação por teclado e link para pular ao conteúdo.
- Menu lateral no desktop, menu móvel no celular e tabelas com rolagem interna.
- Não crie cores novas nas telas. Se faltar um token, adicione em `theme.css` e mapeie em `tailwind.config.ts`.

## Acessibilidade

- Contraste de texto e de ação deve ser conferido antes de novas combinações.
- Botões e controles com altura mínima de 44 px.
- Redução de movimento respeitada.

## Pontos de atenção

Problemas encontrados ao documentar. Corrigir antes de tratar este documento como definitivo:

1. **Valor de cor desatualizado.** A versão anterior deste arquivo dizia que `--color-brand` era `137 23 69` (`#891745`). O valor real é `205 70 100` (`#CD4664`).
2. **Formatos misturados.** Parte das cores está em trio RGB e parte em hexadecimal (`--navigation-primary`, `--sidebar-*`). Isso impede transparências do Tailwind nos tokens em hexadecimal.
3. **Classe `.app-sidebar` sem uso visível.** No painel real, o menu lateral aparece com fundo branco e textos escuros, então não há problema de contraste na tela. A classe `.app-sidebar` em `globals.css` define texto branco, que não se aplica ao menu atual. Ou remover a classe, ou aplicá-la de forma consciente.
4. **Nomes duplicados no Tailwind.** `brand` e `pink` têm o mesmo valor, e `turquesa` e `institucional.turquesa` também. Escolher um nome para cada cor.
5. **`.btn-ghost` e `.btn-secondary` são iguais.** Podem virar um só.
6. **Tokens sem uso.** `--shadow-card-hover` e `--focus-ring` existem, mas nenhuma classe aplica.
7. **Sem escala customizada.** Tipografia, espaçamento e traço usam os padrões do Tailwind.
