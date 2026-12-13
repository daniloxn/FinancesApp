---
name: "Vértice"
description: "Design system minimalista e dark-first para gerenciamento financeiro pessoal mobile em português brasileiro."
---

## Overview

**Vértice** é um sistema de design focado em clareza financeira, serenidade e controle. Pensado exclusivamente para uso mobile em tema escuro (dark mode), o sistema prioriza a leitura imediata de valores monetários em reais (R$), reduzindo ruído visual por meio de tipografia limpa, espaçamento generoso e superfícies tonais discretas.

O estilo combina **Minimalismo Contemporâneo** com **Fintech de Alta Precisão**: sem gradientes chamativos, sem sombras pesadas e sem excesso de cartões empilhados. A interface transmite segurança, organização e domínio sobre o orçamento mensal.

## Colors

A paleta parte de um fundo grafite profundo (`#101114`) e superfícies secundárias elevadas (`#1A1C20`) para criar hierarquia sem depender de bordas pesadas. O verde esmeralda (`#34D399`) atua como única cor de destaque positiva e de ação principal.

- **Fundo Principal (`surface`):** `#101114` — base absoluta de todas as telas.
- **Superfície Secundária (`surface-secondary`):** `#1A1C20` — cartões essenciais, barras de navegação e blocos de resumo.
- **Destaque Esmeralda (`primary`):** `#34D399` — saldo positivo, ações primárias, progresso saudável.
- **Vermelho Suave (`error`):** `#F87171` — exclusivamente para despesas excessivas e limites ultrapassados.
- **Amarelo Alerta (`warning`):** `#FBBF24` — exclusivamente para alertas financeiros e proximidade do teto de gastos.

```yaml
colors:
  surface: "#101114"
  surface-secondary: "#1A1C20"
  surface-elevated: "#24272D"
  on-surface: "#F2F0F4"
  on-surface-muted: "#9CA3AF"
  on-surface-subtle: "#8A919E"
  outline: "#2B2E36"
  outline-subtle: "#1F2228"
  primary: "#34D399"
  on-primary: "#002114"
  primary-container: "#003825"
  on-primary-container: "#68FCBF"
  error: "#F87171"
  on-error: "#410006"
  error-container: "#3B1518"
  on-error-container: "#FFB3B0"
  warning: "#FBBF24"
  on-warning: "#261A00"
  warning-container: "#332609"
  on-warning-container: "#FFDF9F"
```

## Typography

A tipografia utiliza **Inter** para toda a hierarquia de interface, aproveitando seus numerais tabulares (`tabular-nums`) para alinhamento perfeito de valores monetários em reais (R$). **Red Hat Mono** é reservada apenas para códigos curtos ou identificadores técnicos quando necessário.

Os ícones seguem o padrão **Material Symbols Outlined** com traço fino (`weight 300`, sem preenchimento por padrão) para manter leveza visual.

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

As telas mobile utilizam largura de referência de **390 × 844 px**, com grade fluida de coluna única, margem lateral fixa de `20px` (`page-margin`) e ritmo vertical baseado em múltiplos de `4px` e `8px`. A hierarquia prioriza espaço em branco entre seções (`24px` a `32px`) antes de recorrer a caixas ou divisores.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 28px
  page-margin: 20px
```

## Elevation & Depth

A profundidade é construída exclusivamente por **camadas tonais** (`#101114` → `#1A1C20` → `#24272D`) e linhas divisórias sutis de `1px` (`#1F2228` ou `#2B2E36`). Sombras projetadas, brilhos neon, desfoques excessivos (glassmorphism) e gradientes decorativos são evitados para preservar a leitura limpa dos números.

## Shapes

Cantos suavemente arredondados transmitem acolhimento e modernidade sem parecerem infantis. Cartões principais utilizam `16px` (`md`), botões e inputs utilizam `12px` (`DEFAULT`), e pílulas de filtro ou barras de progresso utilizam arredondamento total (`full`).

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

As transições são rápidas, precisas e discretas. Mudanças de estado em botões e abas respondem em `120ms`, enquanto entradas de painéis ou barras de progresso desaceleram suavemente em `240ms`. Nada oscila ou anima sem interação direta do usuário.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  progress-fill:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Tom de voz:** Direto, calmo e encorajador, em português brasileiro natural.
- **Capitalização:** Sentence case em títulos, botões e rótulos ("Limite mensal", "Registrar salário").
- **Valores monetários:** Sempre formatados com `R$`, ponto para milhar e vírgula para centavos (`R$ 7.800,00`), usando `tabular-nums` para evitar saltos visuais.
- **Ações:** Verbos claros que indicam o resultado ("Adicionar despesa", "Ajustar limite", "Salvar salário").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

## Do's and Don'ts

- **Faça:** Priorize o valor monetário como ponto focal de cada bloco; use espaço negativo generoso; mantenha ícones minimalistas de traço fino.
- **Não faça:** Não crie aparência de dashboard administrativo genérico; não empilhe dezenas de cards pequenos; não use gradientes chamativos ou sombras pesadas; não use cores semânticas (vermelho/amarelo) como decoração.
