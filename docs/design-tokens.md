# Design tokens — Checklist Operacional D&D

Documentação dos tokens usados pela aplicação Next.js. A fonte da verdade é o código:

- `src/app/theme.css` — variáveis CSS (primitivos e semânticos)
- `tailwind.config.ts` — mapeamento das variáveis para classes do Tailwind
- `src/app/globals.css` — classes de componentes (`.btn`, `.card`, `.badge` etc.)

Este arquivo deve ser atualizado sempre que um token mudar.

## Como os tokens estão organizados

- **Primitivos**: valores brutos, sem significado de uso (ex.: `gray-900`, `action-shade-30`).
- **Semânticos**: aliases com significado de uso (ex.: `action-primary`, `text`, `surface`). Apontam para primitivos.

Convenção de nomes: **kebab-case** em tudo (`color-action-primary`, `radius-card`, `motion-fast`).

Formato dos valores de cor: a maioria dos tokens é um trio RGB (`23 23 23`), para que o Tailwind aplique transparências (`bg-brand/10`). Alguns tokens de navegação e de menu estão em hexadecimal. Veja a seção "Pontos de atenção".

---

## 1. Primitivos

### 1.1 Cor — escala neutra (gray)

| Token | RGB | Hex |
| --- | --- | --- |
| `color-gray-0` | 255 255 255 | `#FFFFFF` |
| `color-gray-50` | 250 250 250 | `#FAFAFA` |
| `color-gray-100` | 245 245 245 | `#F5F5F5` |
| `color-gray-200` | 229 229 229 | `#E5E5E5` |
| `color-gray-300` | 212 212 212 | `#D4D4D4` |
| `color-gray-400` | 163 163 163 | `#A3A3A3` |
| `color-gray-500` | 115 115 115 | `#737373` |
| `color-gray-600` | 82 82 82 | `#525252` |
| `color-gray-700` | 64 64 64 | `#404040` |
| `color-gray-800` | 38 38 38 | `#262626` |
| `color-gray-900` | 23 23 23 | `#171717` |
| `color-gray-950` | 10 10 10 | `#0A0A0A` |

### 1.2 Cor — ação principal (Paper Hearts)

Base e escala de sombra (shade) e tint, usadas em botões principais.

| Token | Hex |
| --- | --- |
| `color-action-primary` (base) | `#CD4664` |
| `color-action-shade-10` | `#B93F5A` |
| `color-action-shade-20` | `#A43850` |
| `color-action-shade-30` | `#903146` |
| `color-action-shade-40` | `#7B2A3C` |
| `color-action-shade-50` | `#672332` |
| `color-action-shade-60` | `#521C28` |
| `color-action-shade-70` | `#3E151E` |
| `color-action-shade-80` | `#290E14` |
| `color-action-shade-90` | `#15070A` |
| `color-action-tint-10` | `#D25974` |
| `color-action-tint-20` | `#D76B83` |
| `color-action-tint-30` | `#DC7E93` |
| `color-action-tint-40` | `#E190A2` |
| `color-action-tint-50` | `#E6A3B2` |
| `color-action-tint-60` | `#EBB5C1` |
| `color-action-tint-70` | `#F0C8D1` |
| `color-action-tint-80` | `#F5DAE0` |
| `color-action-tint-90` | `#FAEDF0` |

### 1.3 Cor — apoio institucional (teal)

| Token | Hex | Observação |
| --- | --- | --- |
| `color-accent` | `#05918C` (RGB `5 145 140`) | Destaques e apoio |
| `color-navigation-primary` | `#05918C` | Base do menu |
| `color-navigation-text` | `#06736F` | Texto com maior contraste no branco |
| `color-navigation-selected` | `#055B58` | Item selecionado |

### 1.4 Cor — estados

| Token | RGB | Uso |
| --- | --- | --- |
| `color-success` | 12 81 50 | Texto/ícone de concluída |
| `color-success-bg` | 227 241 223 | Fundo de concluída |
| `color-warning` | 107 73 0 | Texto/ícone de pendente ou correção |
| `color-warning-bg` | 255 244 206 | Fundo de pendente ou correção |
| `color-info` | 27 75 145 | Texto/ícone de em andamento |
| `color-info-bg` | 234 242 255 | Fundo de em andamento |
| `color-danger` | 159 33 36 | Texto/ícone de reprovada |
| `color-danger-bg` | 255 238 238 | Fundo de reprovada |

### 1.5 Cor — menu lateral

| Token | Hex |
| --- | --- |
| `color-sidebar-background` | `#FFFFFF` |
| `color-sidebar-hover` | `#DCEFF4` |
| `color-sidebar-selected` | `#E0F2F1` |

### 1.6 Tipografia

| Token | Valor |
| --- | --- |
| `font-body` | `var(--font-inter)`, `-apple-system`, `BlinkMacSystemFont`, `"Segoe UI"`, `"Helvetica Neue"`, `Arial`, `sans-serif` |
| `font-heading` | `var(--font-body)` (herda o corpo) |
| Família carregada | **Inter** (Google Fonts, via `next/font` em `src/app/layout.tsx`) |

Escala de tamanhos, pesos e alturas de linha **não é um token próprio**: usa as classes padrão do Tailwind (`text-xs` a `text-3xl`, `font-semibold`, `font-bold` etc.). Veja a seção "Pontos de atenção".

### 1.7 Espaçamento e gap

Não há tokens de espaçamento próprios. A aplicação usa a escala padrão do Tailwind, com base de **4 px** (`1` = 4 px, `2` = 8 px, `3` = 12 px, `4` = 16 px, `6` = 24 px, `8` = 32 px). Os gaps seguem essa mesma escala (`gap-2`, `gap-3`, `gap-4`).

**Gaps negativos:** não são usados.

### 1.8 Traço (stroke / borda)

| Token | Valor | Observação |
| --- | --- | --- |
| Espessura padrão de borda | `1 px` | Padrão do Tailwind (`border`) |
| `color-border` | RGB `238 238 238` (`#EEEEEE`) | Divisórias e contornos suaves |
| `color-input-border` | RGB `148 148 148` (`#949494`) | Contorno de campos |

Não existem tokens de espessura de traço além da padrão. O foco usa um anel de 2 px (`focus-visible:ring-2`) e um contorno de 2 px (`outline: 2px`).

### 1.9 Raio e elevação (primitivos de forma)

| Token | Valor |
| --- | --- |
| `radius-control` | `8px` |
| `radius-card` | `12px` |
| `shadow-card` | `0 2px 6px rgb(0 0 0 / 0.035), 0 6px 18px -8px rgb(0 0 0 / 0.07)` |
| `shadow-card-hover` | `0 3px 9px rgb(0 0 0 / 0.045), 0 9px 24px -12px rgb(0 0 0 / 0.09)` |
| `shadow-control` | `0 1px 0 rgb(0 0 0 / 0.08)` |

### 1.10 Movimento

| Token | Valor |
| --- | --- |
| `motion-fast` | `150ms` |
| `motion-normal` | `220ms` |
| `motion-ease` | `cubic-bezier(0.2, 0, 0, 1)` |

Respeita `prefers-reduced-motion` (animações reduzidas a 0,01 ms em `globals.css`).

---

## 2. Semânticos (aliases)

Cada token semântico aponta para um primitivo.

### 2.1 Superfícies e texto

| Token semântico | Aponta para | Uso |
| --- | --- | --- |
| `color-background` | `color-gray-0` | Fundo geral das telas |
| `color-surface` | `color-gray-0` | Cards, campos e navegação |
| `color-surface-hover` | `color-gray-50` | Hover de linhas e superfícies |
| `color-text` | `color-gray-900` | Textos e ícones |
| `color-text-muted` | `color-gray-600` | Textos secundários e ajudas |
| `color-border` | `#EEEEEE` | Divisórias |
| `color-input-border` | `#949494` | Contorno de campos |
| `color-on-brand` | `color-gray-0` | Texto sobre ação principal |

### 2.2 Ações

| Token semântico | Aponta para | Uso |
| --- | --- | --- |
| `color-brand` | `color-action-primary` | Ação principal (botão primário) |
| `color-action-primary` | `#CD4664` | Fundo do botão primário |
| `color-action-primary-hover` | `color-action-shade-10` | Hover |
| `color-action-primary-active` | `color-action-shade-20` | Pressionado |
| `color-action-primary-focus` | `color-action-shade-30` | Anel de foco |
| `color-action-primary-disabled` | `color-action-tint-80` | Botão desabilitado (fundo) |
| `color-action-primary-disabled-text` | `color-action-shade-20` | Botão desabilitado (texto) |
| `color-accent` | `#05918C` | Destaque institucional |
| `color-focus-ring` | `brand` a 22 % | Anel de foco |

### 2.3 Navegação lateral

| Token semântico | Aponta para | Uso |
| --- | --- | --- |
| `color-navigation-primary` | `#05918C` | Base do menu |
| `color-navigation-text` | `#06736F` | Texto de leitura |
| `color-navigation-selected` | `#055B58` | Item selecionado |
| `color-sidebar-background` | `#FFFFFF` | Fundo do menu |
| `color-sidebar-hover` | `#DCEFF4` | Hover do item |
| `color-sidebar-selected` | `#E0F2F1` | Item ativo |

### 2.4 Estados

| Token semântico | Aponta para | Uso |
| --- | --- | --- |
| `color-status-success` | `color-success` | Concluída |
| `color-status-success-bg` | `color-success-bg` | Fundo de concluída |
| `color-status-warning` | `color-warning` | Pendente / aguardando correção |
| `color-status-warning-bg` | `color-warning-bg` | Fundo de pendente / correção |
| `color-status-info` | `color-info` | Em andamento |
| `color-status-info-bg` | `color-info-bg` | Fundo de em andamento |
| `color-status-danger` | `color-danger` | Reprovada |
| `color-status-danger-bg` | `color-danger-bg` | Fundo de reprovada |

Status sempre acompanham texto ou ícone, nunca apenas cor.

### 2.5 Tipografia, forma e movimento

| Token semântico | Aponta para |
| --- | --- |
| `font-body` | Inter (primitivo `font-body`) |
| `font-heading` | `font-body` |
| `radius-control` | `8px` |
| `radius-card` | `12px` |
| `shadow-card` | primitivo `shadow-card` |
| `shadow-control` | primitivo `shadow-control` |
| `motion-fast` | `150ms` |
| `motion-normal` | `220ms` |
| `motion-ease` | `cubic-bezier(0.2, 0, 0, 1)` |

---

## 3. Modo escuro

Definido em `:root[data-theme="dark"]` (e `color-scheme: dark`). Redefine os tokens semânticos de superfície, texto, borda, estados e menu. Não redefine a escala de ação.

| Token | Claro | Escuro |
| --- | --- | --- |
| `color-background` | `#FFFFFF` | RGB `23 26 29` |
| `color-surface` | `#FFFFFF` | RGB `36 39 42` |
| `color-text` | `#171717` | RGB `242 244 246` |
| `color-text-muted` | `#525252` | RGB `183 190 199` |
| `color-border` | `#EEEEEE` | RGB `66 72 78` |
| `color-sidebar-background` | `#FFFFFF` | `#24272A` |

---

## 4. Pontos de atenção

Problemas encontrados ao documentar. Recomendo corrigir antes de tratar isso como fonte oficial:

1. **`DESIGN.md` está desatualizado.** O exemplo cita `--color-brand: 137 23 69` (`#891745`), mas o valor real é `205 70 100` (`#CD4664`).
2. **Formato misto de cor.** Parte dos tokens é trio RGB (`23 23 23`) e parte é hexadecimal (`#05918c`). Isso impede usar transparências do Tailwind nos tokens em hexadecimal.
3. **Nomes duplicados no Tailwind.** `brand` e `pink` apontam para a mesma cor, e `turquesa` e `institucional.turquesa` também. Escolha um nome por cor.
4. **`color-on-brand` e o botão primário.** O token define `gray-0`, mas o botão usa `#FFFFFF` direto em `globals.css`.
5. **Tokens sem uso.** `--shadow-card-hover` e `--focus-ring` existem em `theme.css`, mas não são aplicados por nenhuma classe do Tailwind.
6. **Sem escala de tipografia, espaçamento e traço.** Os valores vêm do Tailwind padrão e não estão documentados como tokens do projeto.

---

## 5. Como alterar um token

1. Edite o valor em `src/app/theme.css`.
2. Se criar um token novo, mapeie-o em `tailwind.config.ts` quando precisar de classe utilitária.
3. Atualize este arquivo.
4. Rode `npm run typecheck` e `npm run build`.
