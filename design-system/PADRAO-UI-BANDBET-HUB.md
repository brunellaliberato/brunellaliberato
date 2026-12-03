# Padrão de UI do BandBet Hub

> Padrão de componentes para **todo** o BandBet Hub: dashboard, CRM e demais telas.
> Inspiração: componentes do **BoardUI** (Chip, Combobox, Command Palette, Date Picker, Drawer, Dropdown, Modal, Notification, Number Field, Progress, Search Field, Table, Toast, Tooltip, Auth Card, Notification Center, Settings Modal, Stat Cards).
> Ordem de aplicação: **1º `/growth` (dashboard)** → **2º CRM** → **3º restante do site**.

---

## Sumário

1. [Princípios](#1-princípios)
2. [Stack e dependências](#2-stack-e-dependências)
3. [Tokens: mapeamento BoardUI → Hub](#3-tokens-mapeamento-boardui--hub)
4. [Tipografia, raio, espaçamento e superfícies](#4-tipografia-raio-espaçamento-e-superfícies)
5. [Movimento (motion)](#5-movimento-motion)
6. [Componentes base](#6-componentes-base)
7. [Componentes de aplicação](#7-componentes-de-aplicação)
8. [Regras específicas do dashboard](#8-regras-específicas-do-dashboard)
9. [Regras específicas do CRM](#9-regras-específicas-do-crm)
10. [Acessibilidade](#10-acessibilidade)
11. [Estrutura de pastas](#11-estrutura-de-pastas)
12. [Plano de rollout](#12-plano-de-rollout)
13. [Checklist de PR](#13-checklist-de-pr)

---

## 1. Princípios

1. **Um componente, um lugar.** Todo elemento de UI sai de `components/base` ou `components/application`. Nada de estilo copiado entre telas.
2. **Acessível por construção.** Componentes interativos são construídos sobre **React Aria Components**: teclado, foco, leitura de tela e fechamento com Esc vêm prontos.
3. **Tokens, nunca hex.** Toda cor vem de token do Hub (light e dark). Se o token não existe, cria-se o token, não um hex.
4. **Movimento curto e funcional.** 150 a 300 ms, opacidade + escala + leve blur. Sempre respeitando `prefers-reduced-motion`.
5. **Denso e executivo no dashboard; claro e operacional no CRM.** A mesma biblioteca serve aos dois, mudando densidade, não identidade.
6. **Cor nunca é o único canal.** Status sempre com texto, glifo ou posição junto.
7. **Dado real ou vazio explicado.** Nenhum componente de produção carrega número de exemplo.

---

## 2. Stack e dependências

| Item | Padrão |
|---|---|
| Framework | Next.js App Router |
| Estilo | Tailwind com tokens do Hub; light/dark via `.light` / `.dark` no `<html>` |
| Fonte | **Outfit** |
| Primitivos acessíveis | `react-aria-components` (+ `@internationalized/date` para datas) |
| Animações de lista/toast | `motion` (`motion/react`) só onde há layout animado (Notification, Toast) |
| Gráficos | Recharts (cartesianos); cohort e bullet em CSS grid |
| Tabela (lógica) | `@tanstack/react-table` para ordenar, filtrar e paginar |
| Ícones | **lucide-react** (padrão do Hub). O BoardUI usa Remix Icon: ao portar, trocar `Ri*` pelo equivalente lucide |
| Utilitário de classes | `cx()` (clsx + tailwind-merge) e `sortCx()` para mapas de estilo |

> **Licença:** antes de copiar código do BoardUI (via `npx boardui@latest add ...`), confirmar a licença do pacote e se algum componente é do plano Pro. Os componentes deste guia podem ser reescritos no padrão do Hub usando o BoardUI apenas como referência visual e de comportamento.

---

## 3. Tokens: mapeamento BoardUI → Hub

O BoardUI usa nomes semânticos (`background-primary-default`, `text-secondary` etc.). Ao portar, **substituir pelos tokens do Hub**:

### 3.1 Superfícies e texto

| BoardUI | Hub | Uso |
|---|---|---|
| `bg-background-full` | `bg-bg-base` | Fundo da página, fundo de Modal |
| `bg-background-primary-default` | `bg-bg-surface` | Card, popover, input, toast |
| `bg-background-secondary-default` | `bg-bg-elevated` | Superfície interna, tile de KPI, linha zebrada |
| `bg-background-secondary-hover` / `bg-dropdown-item-hover-background` | `bg-bg-hover` | Hover de linha, item de menu ativo |
| `border-border-button-default` / `border-separator-border` | `border-bg-hover` | Toda borda de 1px |
| `text-text-primary` | `text-t1` | Texto principal, valores |
| `text-text-secondary` | `text-t2` | Descrição, label |
| `text-text-tertiary` | `text-t3` | Placeholder, eixo, timestamp |
| `text-text-disabled` | `text-t4` | Desabilitado |
| `ring-border-focus-ring` | `ring-[rgb(var(--info))]` | Anel de foco (criar token `--focus-ring`) |
| `accent-500/600` | `rgb(var(--accent))` | Ação primária, check, barra de progresso |

### 3.2 Status (Chip, Notification, Toast)

Criar no Hub os pares de status abaixo (fundo + texto), em light e dark:

| Cor do Chip | Significado no Hub | Light (fundo / texto) | Dark (fundo / texto) |
|---|---|---|---|
| `lime` | Positivo / dentro da meta | verde 200 / verde 800 | verde 950 @60% / verde 500 |
| `rose` | Negativo / limite furado | vermelho 200 / 800 | vermelho 950 @60% / 500 |
| `yellow` | Em risco / atenção | amarelo 200 / 800 | amarelo 950 @60% / 500 |
| `cyan` | Valor neutro informativo | ciano 200 / 800 | ciano 950 @60% / 400 |
| `blue` | Em andamento | azul 200 / 800 | azul 950 @60% / 300 |
| `purple` | Destaque / IA / VIP | roxo 100 / 600 | roxo 900 / 300 |
| `neutral` / `gray` / `soft` | Tag sem semântica | `bg-bg-elevated` / `text-t2` | idem |

Tokens a criar: `--status-{cor}-bg` e `--status-{cor}-text` para cada cor, mais `--notification-{information|success|error}-bg/fg`.

> **Semântica do Hub manda:** verde = bom, vermelho = ruim, amarelo = risco. Em métricas onde **cair é bom** (CAC, bônus/GGR, payback, churn), o componente recebe `invert` e a cor segue o sentido do bom, não o sinal do número.

---

## 4. Tipografia, raio, espaçamento e superfícies

### 4.1 Escala tipográfica

| Token BoardUI | Equivalente Hub | Uso |
|---|---|---|
| `text-caption-1-medium` (12/16/500) | `text-[12px] font-medium` | Tag, chip caption, timestamp |
| `text-body-2-medium` (13/18/500) | `text-[13px] font-medium` | Item de menu compacto |
| `text-body-medium` (14/20/500) | `text-[14px] font-medium` | Label, título de modal, item de menu |
| `text-body-regular` (14/20/400) | `text-[14px]` | Descrição, corpo |
| `text-headline-medium` | `text-[17px] font-semibold` | Nome em drawer de perfil |
| `text-title-2/3-medium` | `text-[20px] font-semibold` | Título de página do CRM |
| `text-title-1-medium` / `display-4` | `text-[1.375rem] font-bold tracking-tight` | Valor de KPI |

No **dashboard** prevalece a escala densa da skill `/growth` (eyebrow 10px uppercase, valor 1.375rem, delta 11px). No **CRM** usa-se a escala acima.

Todo número: `tabular-nums`.

### 4.2 Raio

| BoardUI | px | Uso no Hub |
|---|---|---|
| `rounded-md` | 6 | Chip, tag, botão de ícone pequeno |
| `rounded-lg` | 8 | Tooltip, célula de calendário |
| `rounded-2lg` | 10 | Item de menu, input, botão, trigger |
| `rounded-xl` | 12 | **Card do dashboard** (padrão Hub) |
| `rounded-2xl` | 16 | Popover/dropdown, card do CRM, command palette |
| `rounded-3xl` | 24 | Modal, drawer, popover de calendário |

### 4.3 Alturas de controle

| Tamanho | Altura | Uso |
|---|---|---|
| `medium` (padrão) | 36px | Input, Select, Combobox, Search, Number Field |
| `small` | 32px | Filtros de tabela, barras de ferramentas densas |
| Linha de menu compacta | ~32px (`px-2 py-1.5`) | Select, Combobox, Dropdown compacto |
| Linha de tabela | `px-3 py-2.5` | Tabelas do CRM |

### 4.4 Sombras

- **Dashboard:** sem sombra em card (regra da skill `/growth`). Só borda `border-bg-hover`.
- **Overlays** (dropdown, popover, tooltip, toast, modal): podem usar sombra de elevação (`shadow-dropdown`), porque flutuam sobre o conteúdo. Criar token `--shadow-dropdown` em light e dark.

---

## 5. Movimento (motion)

| Elemento | Entrada | Saída | Duração / curva |
|---|---|---|---|
| Dropdown, Select, Combobox, Date Picker | `opacity 0 → 1`, `scale .95 → 1`, `blur 2px → 0` | inverso | 150ms ease-out |
| Tooltip | `scale .9`, `blur 4px` | inverso | 200ms ease-out |
| Command Palette | `translateY 10px`, `scale .98`, `blur 4px` | inverso | 200ms ease-out |
| Modal | `scale .85`, `blur 4px`, backdrop `black/70` | inverso | 300ms `cubic-bezier(0.32,0.72,0,1)` |
| Drawer | desliza da borda `calc(100% + 24px)`, `blur 4px`, backdrop `black/40` | inverso | 300ms mesma curva |
| Notification / Toast | `y 12px`, `scale .97`, `blur 4px` | `y 8px`, `scale .96` | 250ms entrada / 180ms saída; pilha com spring |
| Chip, tag | entra/sai por largura com blur 2px | inverso | 200 / 180ms |
| Progress | preenchimento por `translate` | — | 500ms `cubic-bezier(0.22,1,0.36,1)` |

Regras:
- **Sempre** `motion-safe:` para escala/blur/translate; com redução de movimento, fica só o fade.
- Animar só `opacity`, `transform`, `filter`. Nunca `width`/`height` em loop (exceto colapso pontual de tag).
- Nada de animação decorativa contínua no dashboard.

---

## 6. Componentes base

Para cada componente: **o que é**, **quando usar**, **anatomia**, **adaptação ao Hub**.

### 6.1 Chip

- **O que é:** etiqueta colorida em 3 ênfases.
  - `bold` (py 2px, 14px medium): status e deltas (`+12,5%`)
  - `subtle` (py 4px, 14px medium): valores (`R$ 3.252`)
  - `caption` (py 4px, 12px medium): tags (`Afiliado`, `VIP`)
- **Anatomia:** `inline-flex rounded-md px-1.5 whitespace-nowrap`.
- **Cores:** ver tabela 3.2. Exportar `CHIP_COLORS` para ser reaproveitado por tags do Combobox e da Tabela.
- **Hub:** adicionar prop `invert` para chips de delta e sempre incluir glifo (`▲`/`▼`) em delta. Criar também `StatusDot` (ponto 8px + texto) para status em tabela.
- **Uso no CRM:** status do usuário (Ativo, Pré-churn, Churn, VIP), segmento, tier.

### 6.2 Search Field

- **Quando usar:** filtrar lista, tabela ou central de ajuda enquanto digita.
- **Anatomia:** input 36px, formato **pill** por padrão (`shape="rounded"` dentro de formulário), ícone de busca à esquerda, botão limpar que aparece com fade + escala quando há texto, spinner no lugar do ícone com `isLoading`.
- **Teclado:** Esc limpa, Enter dispara `onSubmit`; botão limpar fora da ordem de tab.
- **Hub:** busca de usuário no CRM (ID, e-mail, CPF mascarado), busca em tabelas do dashboard. Debounce de 250ms em busca no servidor.

### 6.3 Combobox

- **Quando usar:** escolher em lista longa digitando (responsável, segmento, campanha, afiliado, país).
- **Single:** check no item selecionado. **Multiple:** checkbox em cada linha, lista fica aberta, cada escolha vira tag no campo (tag usa `CHIP_COLORS`), Backspace no campo vazio remove a última.
- **Lista:** abre com a largura do campo, mostra 6,5 linhas (deixa claro que rola), blur progressivo no topo ao rolar, estado vazio "Nenhum resultado".
- **Hub:** filtros de segmentação do CRM (múltiplos segmentos, múltiplos produtos), seleção de dono na fila de decisão do dashboard.

### 6.4 Number Field

- **Quando usar:** valores numéricos com limite: valor de bônus, % de cashback, rollover, quantidade.
- **Anatomia:** input com botões `−` e `+` à direita; formatação por localidade via `formatOptions` (`currency: 'BRL'`, `style: 'percent'`); trava em `minValue`/`maxValue` ao sair do campo; setas, Home/End e segurar o botão repetem.
- **Hub:** sempre `locale pt-BR`. Em campos de valor de promoção, mostrar `hint` com o limite regulatório/interno (ex.: "Máx. R$ 500 por usuário").

### 6.5 Date Picker / Date Range Picker

- **Range:** dois meses lado a lado, barra lateral de atalhos (Hoje, Ontem, Últimos 7 dias, Este mês, Mês passado…), rodapé com datas editáveis `DD/MM/AAAA` e **Cancelar / Aplicar** (só aplica ao clicar).
- **Single:** mesmo painel de mês, um mês só.
- **Visual:** intervalo como faixa contínua (fundo `date-range` preenche o espaço entre células), início/fim com fundo mais forte, célula 32px, popover `rounded-3xl`.
- **Hub:** filtro global de período do dashboard e do CRM. Atalhos em pt-BR e já com **MTD**, **Mês anterior**, **Mesmo mês ano passado**. Semana começa na segunda (`pt-BR`).

### 6.6 Dropdown (menu)

- **Diferença do Select:** Select escolhe um valor; Dropdown é menu de **ações** agrupadas.
- **Painel:** `bg-bg-surface`, borda 1px, `rounded-2xl`, padding 10px, sombra de dropdown; variante `compact` (padding 4px, linhas `px-2 py-1.5`).
- **Linhas:** `rounded-2lg`, hover `bg-bg-hover`, 4px entre linhas, grupos com label `text-t2`, divisor de 1px sangrando até a borda.
- **Comportamento:** não-modal (não trava o scroll da página), fecha ao clicar fora, clicar no gatilho aberto fecha.
- **Hub:** menu "…" de ações em linha de tabela do CRM (Ver perfil, Adicionar a segmento, Enviar comunicação, Bloquear), menu da conta, menu de exportação.

### 6.7 Tooltip

- **Visual:** superfície clara `bg-bg-surface`, borda 1px, `rounded-lg`, seta apontando o gatilho, tamanhos `sm` (12px) e `md` (14px), largura máx. 240px.
- **Comportamento:** abre no hover e no foco, sem atraso; vira de lado para caber na tela.
- **Hub:** definição de métrica (ex.: "NGR = GGR − bônus − impostos"), valor completo de número compacto (`R$ 20,6M` → `R$ 20.640.312`). Ícone de info clicável também abre (toque no celular).

### 6.8 Progress (barra e anel)

- **Barra:** trilho `bg-bg-hover`, preenchimento `accent`, alturas 4/6/8px, rótulo + valor na linha de cima, descrição embaixo. **Indeterminado:** faixa de luz varrendo o trilho.
- **Anel:** 16/24/32px para espaços pequenos (célula de tabela, card de upload).
- **Hub:** progresso de tarefas (importação de base, exportação, disparo de campanha). **No dashboard, progresso de meta NÃO usa esta barra:** usa o bullet chart (PacingCard) da skill `/growth`.

### 6.9 Modal e Alert Dialog

- **Modal:** centralizado, backdrop `black/70`, painel `rounded-3xl` com padding 16px, larguras 400/480/640/800px. Partes: `ModalHeader` (título 14px medium, descrição, ícone opcional, botão fechar), `ModalBody` (rola sozinho com blur no topo), `ModalFooter` (ações à direita; empilhadas no celular com a primária em cima).
- **Alert Dialog:** confirmação destrutiva: `role="alertdialog"`, não fecha clicando fora, foco começa em **Cancelar**, botão de confirmar vermelho, aceita `onConfirm` assíncrono (spinner + texto "Excluindo…", fica aberto se falhar).
- **Hub:** Modal para criar/editar (segmento, campanha, régua). Alert Dialog para excluir segmento, cancelar disparo, bloquear usuário. Ações irreversíveis exigem digitar o nome do item (`isConfirmDisabled`).

### 6.10 Drawer (gaveta)

- **O que é:** painel que desliza de uma borda (`start`, `end`, `top`, `bottom`), flutuando 12px dentro da tela, `rounded-3xl`, larguras 320/400/600px. Reaproveita Header/Body/Footer do Modal.
- **Hub:**
  - **CRM:** perfil rápido do usuário a partir da tabela (sem sair da lista): dados, tier, saldo, últimos depósitos, segmentos, histórico de comunicação, ações.
  - **Dashboard:** detalhamento de uma métrica ao clicar no KPI (série completa, quebra por canal), filtros avançados.

### 6.11 Notification e Toast

- **Notification (cartão):** ícone por status (neutro, informação, sucesso, erro) ou avatar com presença, título + timestamp, descrição, até 2 botões, fechar no canto, barra de contagem de 3px quando tem auto-fechamento.
- **Toast (API):** `toast.success()`, `toast.error()`, `toast.info()`, `toast.update(id)`, `toast.dismiss(id)`. Um `<Toaster />` na raiz do app, máximo 3 na tela, 5s padrão, pausa com mouse/foco em cima, erros anunciados como alerta.
- **Hub:**
  - Sucesso: "Segmento salvo", "Campanha agendada para 12/12 às 18h".
  - Erro: sempre com causa e próximo passo ("Falha ao exportar: período maior que 90 dias. Reduza o intervalo.").
  - Ação longa: `toast("Exportando…", { duration: Infinity })` → `toast.update` quando terminar.
  - Desfazer: ações reversíveis mostram botão **Desfazer** no toast em vez de Alert Dialog.

### 6.12 Command Palette (⌘K)

- **O que é:** busca global de páginas e ações aberta com **⌘K / Ctrl+K**.
- **Visual:** backdrop `black/20`, painel 520px a 12vh do topo, `rounded-2xl`, campo de busca 40px, linhas 32px com ícone, descrição e atalho (`Kbd`), destaque que desliza entre linhas, rodapé com dicas de teclado.
- **Comportamento:** filtro sem acento e sem caixa, Enter executa, Esc limpa e depois fecha, foco volta ao lugar de origem.
- **Hub — seções sugeridas:**
  - **Ir para:** Growth, Cohort, Whales, Afiliados, Tráfego Pago, CRM › Usuários, Segmentos, Réguas, Campanhas.
  - **Ações:** Novo segmento, Nova campanha, Exportar período atual, Alternar tema.
  - **Buscar usuário:** por ID ou e-mail (busca no servidor, `filter={null}`).

### 6.13 Table

- **Base:** React Aria (semântica, teclado, seleção de linhas, coluna ordenável) + TanStack Table (ordenar, filtrar, paginar).
- **Estilo:** cabeçalho `bg-bg-elevated`, `th` `px-3 py-2.5 text-t3 text-[13px] font-medium`, `td` `px-3 py-2.5 text-t1`, borda entre linhas (não depois da última), números alinhados à direita com `tabular-nums`.
- **Hub:**
  - Barra acima da tabela: Search Field (pill) + Combobox de filtros + Date Range Picker + botão de exportar.
  - Status em Chip ou StatusDot; ações em Dropdown "…"; clique na linha abre Drawer.
  - Estado vazio explicativo e skeleton com a mesma altura das linhas.
  - Paginação no rodapé com total ("1–50 de 12.384").

---

## 7. Componentes de aplicação

### 7.1 Stat Cards (KPI)

O BoardUI tem duas variantes: `plain` (ícone, label, valor, chip de delta) e `footer` (bloco de ícone com gradiente, tooltip de info, valor grande, faixa inferior com legenda de comparação e pílula de delta).

**Adaptação obrigatória ao Hub:**

| Do BoardUI | No Hub |
|---|---|
| Ícone dentro de bloco com gradiente colorido | **Removido no dashboard** (veto da skill `/growth`: ícone em círculo/bloco colorido e gradiente). No CRM, ícone neutro 16px opcional |
| Valor + delta | Mantém, com `invert` em métricas de custo e glifo ▲▼ |
| Tooltip de info | **Mantém**: definição da métrica + valor completo |
| Faixa de rodapé "From last month" | **Mantém**, em pt-BR e explícita: "vs mês anterior", "vs ago/2025" |
| Sem meta, sem tendência | **Acrescenta** sparkline 36px e linha de meta com folga (regra de três: valor, comparação, referência, tendência) |
| `shadow-card` na faixa | Sem sombra no dashboard; faixa em `bg-bg-elevated` |

Resultado: o **KpiCard** do Hub = estrutura da variante `footer` do BoardUI + regras da skill `/growth`.

### 7.2 Notification Center

- Caixa de entrada com abas **Todas / Menções / Sistema** (Segmented Control com contador), grupos por data (Hoje, Ontem), ponto de não lida, ações em linha, "Marcar todas como lidas", estado vazio.
- **Hub:** sino no header com alertas de guardrail ("Bônus/GGR passou de 18%"), conclusão de exportações e importações, aprovações pendentes de campanha. Cada alerta de métrica leva **métrica · delta · limite · dono · ação** (não só a bolinha colorida).

### 7.3 Settings Modal

- Modal de configurações com navegação interna (Geral, Perfil, Ferramentas, Armazenamento).
- **Hub:** Geral (tema, idioma, fuso), Perfil, Integrações (Smartico, BI, ESP de e-mail), Notificações (quais alertas recebo), Metas do mês (quem tem permissão).

### 7.4 Auth Card

- Cartão de login com e-mail/senha, provedores sociais abaixo do formulário (empilhado, em linha ou grade), etapa de verificação por código (OTP), variante dividida com imagem.
- **Hub:** login interno com e-mail corporativo + SSO (Google Workspace) e etapa de código. Sem cadastro aberto.

---

## 8. Regras específicas do dashboard

A skill **`growth-dashboard-bandbet`** continua sendo a regra superior para `/growth`. Este padrão **complementa**, nunca contradiz. Em conflito, vale a skill:

| Tema | Regra |
|---|---|
| Cards | `rounded-xl border border-bg-hover bg-bg-surface p-4`, **sem sombra**, sem gradiente |
| Proibidos | Gauge, donut, score 0–100 como peça principal, parede de barras de progresso, legenda nativa do Recharts |
| Progresso de meta | Bullet chart (PacingCard), não `ProgressBar` |
| Componentes do BoardUI usados no dash | Chip (delta/status), Tooltip (definições), Date Range Picker (período), Drawer (detalhe do KPI), Table (fila de decisão), Toast (exportação), Command Palette (navegação), Search Field (tabelas) |
| Densidade | Escala tipográfica densa da skill; controles `small` (32px) nas barras de filtro |

---

## 9. Regras específicas do CRM

| Tela | Componentes |
|---|---|
| Lista de usuários | Table + Search Field + Combobox múltiplo (segmentos) + Date Range Picker + Chip de status + Dropdown de ações + Drawer de perfil |
| Perfil do usuário | Drawer (rápido) ou página; Stat Cards plain (Depósitos, GGR, Bônus/GGR, Último acesso); linha do tempo de comunicação |
| Segmentos | Table + Modal de criar/editar + Number Field (limites) + Alert Dialog para excluir |
| Réguas / jornadas | Lista + Drawer de detalhes + Progress para disparos em andamento + Toast ao publicar |
| Campanhas | Date Picker (agendamento) + Number Field (valor do bônus, rollover) + Alert Dialog para cancelar disparo |
| Global | Command Palette (⌘K), Notification Center (sino), Settings Modal, Toaster na raiz |

Densidade do CRM: controles `medium` (36px), escala tipográfica da seção 4.1, cards `rounded-2xl`.

---

## 10. Acessibilidade

- Componentes interativos sobre React Aria: não reimplementar foco, teclado ou ARIA à mão.
- Contraste de texto ≥ 4.5:1; `text-t3` só em label ≥ 10px semibold.
- Foco visível em tudo: `ring-2` com o token de foco.
- Alvo interativo ≥ 32px (botão fechar pequeno compensa com área de toque).
- Status com texto/glifo além da cor.
- Gráfico com `role="img"` e `aria-label` descrevendo a leitura.
- Toast de erro com `role="alert"`; demais `role="status"`.
- `prefers-reduced-motion`: só fade.
- Testar sempre em **light e dark**, em 1280px e 768px.

---

## 11. Estrutura de pastas

```
components/
├── base/
│   ├── badges/chip.tsx              # Chip, CHIP_COLORS, StatusDot
│   ├── buttons/                     # Button, CloseButton, LinkButton
│   ├── combobox/combobox.tsx
│   ├── command-palette/command-palette.tsx
│   ├── date-picker/                 # shared.tsx, date-picker.tsx, date-range-picker.tsx
│   ├── drawer/drawer.tsx
│   ├── dropdown/                    # dropdown.tsx, menu-styles.ts
│   ├── input/                       # Input, InputBase, Label, HintText
│   ├── kbd/kbd.tsx
│   ├── modal/modal.tsx              # Modal, AlertDialog
│   ├── notification/notification.tsx
│   ├── number-field/number-field.tsx
│   ├── progress/progress.tsx
│   ├── search-field/search-field.tsx
│   ├── table/table.tsx
│   ├── toast/toast.tsx
│   └── tooltip/tooltip.tsx
├── application/
│   ├── dashboard/                   # KpiCard, PacingCard, DecisionQueue (skill /growth)
│   ├── notification-center/
│   ├── settings/settings-modal.tsx
│   └── auth/auth-card.tsx
└── foundations/
    ├── scroll-fade/                 # blur progressivo ao rolar listas
    └── direction/
lib/
├── fmt.ts                           # formatação pt-BR (brl, brlCompact, pct, pp, delta)
└── cx.ts                            # cx(), sortCx()
```

Arquivo de estilos compartilhados de menu (`menu-styles.ts`) concentra `MENU_POPOVER_SURFACE`, `MENU_ITEM`, `MENU_ITEM_ACTIVE`, `MENU_ITEM_COMPACT`: Select, Combobox e Dropdown usam as mesmas constantes.

---

## 12. Plano de rollout

### Fase 0: Fundação (antes de tudo)
- [ ] Criar tokens que faltam: status (`--status-*`), notification (`--notification-*`), `--focus-ring`, `--shadow-dropdown`, `--date-range-bg/edge`.
- [ ] Instalar `react-aria-components`, `@internationalized/date`, `motion`, `@tanstack/react-table`.
- [ ] Criar `cx`/`sortCx`, `fmt`, `menu-styles`, `ScrollFade`.
- [ ] Montar `<Toaster />` na raiz.

### Fase 1: Dashboard `/growth`
- [ ] Chip com `invert` nos deltas de todos os KPIs.
- [ ] KpiCard (base `footer` adaptada) com tooltip de definição.
- [ ] Date Range Picker no filtro de período (atalhos MTD, mês anterior, ano anterior).
- [ ] Drawer de detalhe ao clicar em KPI.
- [ ] Table na fila de decisão.
- [ ] Toast na exportação.
- [ ] Command Palette global.

### Fase 2: CRM
- [ ] Lista de usuários (Table + Search + Combobox + Drawer de perfil).
- [ ] Segmentos (Modal + Number Field + Alert Dialog).
- [ ] Campanhas e réguas (Date Picker, Progress, Toast).
- [ ] Notification Center no header.

### Fase 3: Resto do site
- [ ] Settings Modal, Auth Card, revisão de todas as telas restantes contra este padrão.
- [ ] Remover componentes antigos duplicados.

---

## 13. Checklist de PR

- [ ] Usa componente de `components/base` ou `application`, sem estilo duplicado.
- [ ] Nenhum hex solto: só tokens do Hub.
- [ ] Light e dark conferidos.
- [ ] Teclado: Tab, Enter, Esc e setas funcionam; foco visível.
- [ ] `prefers-reduced-motion` respeitado.
- [ ] Números em pt-BR com `tabular-nums`; `p.p.` para ponto percentual; `invert` em métricas de custo.
- [ ] Status com texto ou glifo além da cor.
- [ ] Estados vazio, carregando (skeleton da mesma altura) e erro implementados.
- [ ] Nenhum dado inventado em componente de produção.
- [ ] Ícones lucide-react, 14–16px.
- [ ] No dashboard: checklist da skill `growth-dashboard-bandbet` também passa.
