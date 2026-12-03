# Componentes BoardUI: referência

Coleção dos componentes BoardUI usados como padrão de interface: descrição, comando de instalação, exemplo de uso e código-fonte.

**Instalação geral:** `npx boardui@latest add <componente>`
**Servidor MCP:** `npx -y boardui@latest mcp`

---

## Sumário

| # | Componente | Instalação |
|---|---|---|
| 1 | [Chip](#1-chip) | `npx boardui@latest add chip` |
| 2 | [Combobox](#2-combobox) | `npx boardui@latest add combobox` |
| 3 | [Paleta de comandos](#3-paleta-de-comandos) | `npx boardui@latest add command-palette` |
| 4 | [Seletor de data](#4-seletor-de-data) | `npx boardui@latest add date-range-picker` |
| 5 | [Gaveta](#5-gaveta) | `npx boardui@latest add drawer` |
| 6 | [Menu suspenso](#6-menu-suspenso) | `npx boardui@latest add dropdown` |
| 7 | [Modal](#7-modal) | `npx boardui@latest add modal` |
| 8 | [Notificação](#8-notificação) | `npx boardui@latest add notification` |
| 9 | [Campo numérico](#9-campo-numérico) | `npx boardui@latest add number-field` |
| 10 | [Progresso](#10-progresso) | `npx boardui@latest add progress` |
| 11 | [Campo de busca](#11-campo-de-busca) | `npx boardui@latest add search-field` |
| 12 | [Tabela](#12-tabela) | `npx boardui@latest add table` |
| 13 | [Toast](#13-toast) | `npx boardui@latest add toast` |
| 14 | [Dica (Tooltip)](#14-dica-tooltip) | `npx boardui@latest add tooltip` |
| 15 | [Card de autenticação](#15-card-de-autenticação) | `npx boardui@latest add auth-card` |
| 16 | [Central de notificações](#16-central-de-notificações) | `npx boardui@latest add notification-center` |
| 17 | [Modal de configurações](#17-modal-de-configurações) | `npx boardui@latest add settings-modal` |
| 18 | [Cards de indicadores](#18-cards-de-indicadores) | `npx boardui@latest add stat-cards` |

### Instalar todos de uma vez

```bash
npx boardui@latest add chip combobox command-palette date-range-picker drawer dropdown modal notification number-field progress search-field table toast tooltip auth-card notification-center settings-modal stat-cards
```

---

## 1. Chip

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/chip |
| **Instalação** | `npx boardui@latest add chip` |
| **Registry JSON** | https://www.boardui.com/r/chip.json |

> Chips de etiqueta coloridos em três níveis de ênfase - negrito para status e deltas, sutil para valores, legenda para tags - entre sete pares de cores, além do indicador StatusDot.

### Uso

```tsx
import { Chip } from "@/components/base/badges/chip";

export function Example() {
  return (
    <div className="flex items-center gap-3">
      <Chip variant="bold" color="lime">+12.5%</Chip>
      <Chip variant="subtle" color="cyan">$3.252</Chip>
      <Chip variant="caption" color="rose">Backend Engineer</Chip>
    </div>
  );
}
```

### Código-fonte

```tsx
// components/base/badges/chip.tsx
import type { HTMLAttributes, Ref } from "react";
import { cx, sortCx } from "@/utils/cx";

/**
 * Figma source: Board UI → dashboard 1 "Chip" layers (status chips, delta
 * chips, price chips, role chips — e.g. nodes 3731:3273, 3731:3094, 3731:3280,
 * 3731:3055).
 *
 * Colored label chip. Three emphasis levels, all rounded radius/md (6px),
 * px 6:
 *
 *   bold    py 2, Body 1/Medium   (14/20/500) — status + percentage deltas
 *   subtle  py 4, Body 1/Medium   (14/20/500) — price chips
 *   caption py 4, Caption 1/Medium (12/16/500, tracking .15) — role tags
 *
 * Status pairs are semantic so the same component follows both Figma modes:
 *   lime    light 200/800 · dark 950 @ 60% / 500
 *   rose    light 200/800 · dark 950 @ 60% / 500
 *   yellow  light 200/800 · dark 950 @ 60% / 500
 *   cyan    light 200/800 · dark 950 @ 60% / 400
 *   blue    light 200/800 · dark 950 @ 60% / 300 (same dark status recipe;
 *           first needed by the medical template's "In treatment" status)
 *   purple  light 100/600 · dark 900/300 (AI profile delta chips)
 *   neutral bg color/neutral/200 text color/neutral/500
 *   gray    bg color/neutral/100 text color/neutral/800
 *   soft    bg background/secondary/default text text/secondary
 */

type ChipVariant = "bold" | "subtle" | "caption";
export type ChipColor = "orange" | "lime" | "rose" | "yellow" | "cyan" | "blue" | "purple" | "neutral" | "gray" | "soft";

/** Background and text pair per colour, shared with Tag Group's tags. */
export const CHIP_COLORS: Record<ChipColor, string> = {
  orange: "bg-status-orange-background text-status-orange-text",
  lime: "bg-status-lime-background text-status-lime-text",
  rose: "bg-status-rose-background text-status-rose-text",
  yellow: "bg-status-yellow-background text-status-yellow-text",
  cyan: "bg-status-cyan-background text-status-cyan-text",
  blue: "bg-status-blue-background text-status-blue-text",
  purple: "bg-status-purple-background text-status-purple-text",
  neutral: "bg-background-tertiary-default text-text-secondary",
  gray: "bg-background-secondary-default text-text-primary",
  soft: "bg-background-secondary-default text-text-secondary",
};

export interface ChipProps extends HTMLAttributes<HTMLSpanElement> {
  variant?: ChipVariant;
  color?: ChipColor;
  ref?: Ref<HTMLSpanElement>;
}

const styles = sortCx({
  base: "inline-flex items-center justify-center rounded-md px-1.5 whitespace-nowrap transition-[padding,font-size] duration-200 ease",
  variant: {
    bold: "py-0.5 text-body-medium",
    subtle: "py-1 text-body-medium",
    caption: "py-1 text-caption-1-medium",
  },
  color: CHIP_COLORS,
});

export function Chip({
  variant = "bold",
  color = "neutral",
  className,
  ref,
  ...props
}: ChipProps) {
  return (
    <span
      ref={ref}
      className={cx(styles.base, styles.variant[variant], styles.color[color], className)}
      {...props}
    />
  );
}
```

---

## 2. Combobox

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/combobox |
| **Instalação** | `npx boardui@latest add combobox` |
| **Registry JSON** | https://www.boardui.com/r/combobox.json |

> Digite para filtrar uma lista e escolher nela: responsáveis, fusos horários, países ou rótulos próprios.

### Uso

```tsx
import { RiSearchLine } from "@remixicon/react";
import { Avatar } from "@/components/base/avatar/avatar";
import { ComboBox, ComboBoxItem } from "@/components/base/combobox/combobox";

const people = [
  { id: "maya", name: "Maya Chen", email: "maya@acme.com" },
  { id: "leo", name: "Leo Park", email: "leo@acme.com" },
  { id: "sofia", name: "Sofia Rossi", email: "sofia@acme.com" },
];

export function Example() {
  return (
    <ComboBox
      label="Assignee"
      placeholder="Search people"
      leadingIcon={RiSearchLine}
      defaultItems={people}
      defaultSelectedKey="maya"
      className="w-full max-w-[320px]"
    >
      {(person) => (
        <ComboBoxItem id={person.id} textValue={person.name}>
          <Avatar size="xs" initials={person.name[0]} />
          <span className="truncate">{person.name}</span>
          <span className="truncate text-body-2-regular text-text-tertiary">{person.email}</span>
        </ComboBoxItem>
      )}
    </ComboBox>
  );
}
```

### Código-fonte

```tsx
// components/base/combobox/combobox.tsx
"use client";

import { createContext, useCallback, useContext, useEffect, useLayoutEffect, useRef, useState } from "react";
import type { ComponentType, ReactNode, Ref, RefObject } from "react";
import {
  Button as AriaButton,
  ComboBox as AriaComboBox,
  ComboBoxStateContext as AriaComboBoxStateContext,
  ComboBoxValue as AriaComboBoxValue,
  Group as AriaGroup,
  Header as AriaHeader,
  Input as AriaInput,
  ListBox as AriaListBox,
  ListBoxItem as AriaListBoxItem,
  ListBoxSection as AriaListBoxSection,
  Popover as AriaPopover,
} from "react-aria-components";
import type {
  ComboBoxProps as AriaComboBoxProps,
  Key,
  ListBoxItemProps as AriaListBoxItemProps,
  ListBoxSectionProps as AriaListBoxSectionProps,
} from "react-aria-components";
import { RiCheckLine, RiCloseLine } from "@remixicon/react";
import { CHIP_COLORS } from "@/components/base/badges/chip";
import type { ChipColor } from "@/components/base/badges/chip";
import { CheckboxGlyph } from "@/components/base/checkbox/checkbox-glyph";
import {
  MENU_ITEM,
  MENU_ITEM_ACTIVE,
  MENU_ITEM_COMPACT,
  MENU_ITEMS_CONTAINER,
  MENU_POPOVER_COMPACT,
  MENU_POPOVER_SURFACE,
} from "@/components/base/dropdown/menu-styles";
import { HintText } from "@/components/base/input/hint-text";
import { InputBase, inputElementClassName, inputFieldClassName, type InputSize } from "@/components/base/input/input";
import { Label } from "@/components/base/input/label";
import { useDirection } from "@/components/foundations/direction/direction";
import { ChevronDownSmall } from "@/components/foundations/icons/chevrons";
import { ScrollFade, useScrollFade } from "@/components/foundations/scroll-fade/scroll-fade";
import { cx } from "@/utils/cx";

/**
 * ComboBox — a text field that filters a list as you type: pick an assignee,
 * a country, a timezone. Built on React Aria's ComboBox, so the list is a
 * real listbox with arrow-key navigation, typeahead filtering, and
 * screen-reader announcements.
 *
 *   <ComboBox label="Assignee" placeholder="Search people" defaultItems={people}>
 *     {(person) => <ComboBoxItem textValue={person.name}>…</ComboBoxItem>}
 *   </ComboBox>
 *
 * The field is Input's own InputBase (same surface, hover and focus rings,
 * invalid and disabled states), with the toggle in its trailing slot. The
 * list is Select's compact dropdown: the shared menu surface and motion, a
 * 14px panel over px-2 py-1.5 rows 4px apart, the hover surface on the
 * focused row, and a check on the selected one. It opens under the whole
 * field at the field's width, rather than under the bare input React Aria
 * would anchor to.
 *
 * The panel's 4px padding belongs to the scrolling list, not to the panel
 * around it, so a long list scrolls right to the panel's edge (under the
 * shared progressive top blur) instead of being cut off short of it.
 *
 * `selectionMode="multiple"` is the pick-several variant:
 *
 *   <ComboBox label="Assignees" selectionMode="multiple" defaultValue={["maya"]} defaultItems={people}>
 *     {(person) => <ComboBoxItem textValue={person.name}>…</ComboBoxItem>}
 *   </ComboBox>
 *
 * Every row leads with a checkbox, the list stays open while you pick, and
 * each pick becomes a tag in the field, which grows to wrap them. The input
 * is then only a search: it clears after each pick. A tag shows its remove
 * button on hover (always, on touch screens) and leaves with a short collapse;
 * Backspace in the empty input removes the last one. Tags are neutral pills
 * by default; `tagColor` gives them Chip's colour pairs, the table's status
 * chips, as one colour or per row. Read the picks with `value` / `onChange`
 * (an array of keys). It picks from the list only:
 * `allowsCustomValue` is ignored in this mode, where React Aria would clear
 * the whole selection on blur.
 */

type IconComponent = ComponentType<{ className?: string; "aria-hidden"?: boolean | "true" | "false" }>;

export type ComboBoxSelectionMode = "single" | "multiple";

/** Rows follow the field's size, as Select's do. */
const SizeContext = createContext<InputSize>("medium");

export interface ComboBoxProps<T extends object, M extends ComboBoxSelectionMode = "single">
  extends Omit<AriaComboBoxProps<T, M>, "children" | "className"> {
  label?: ReactNode;
  /** Help text under the field; shown in the error colour while invalid. */
  hint?: ReactNode;
  placeholder?: string;
  leadingIcon?: IconComponent;
  /** `medium` (default, 36px) or `small` (32px), as Input. Small rows take the smaller type too. */
  size?: InputSize;
  /** Shown in the list when nothing matches. */
  emptyMessage?: ReactNode;
  /**
   * Multiple only: a tag's content, for rows that come from `items` or
   * `defaultItems`. Tags show the row's text when omitted, and always for
   * rows written by hand.
   */
  renderTag?: (item: T, text: string) => ReactNode;
  /**
   * Multiple only: one of Chip's colours for the tags, or a function of the
   * row to colour each its own way (rows from `items` or `defaultItems`).
   * Tags are neutral pills when omitted.
   */
  tagColor?: ChipColor | ((item: T) => ChipColor | undefined);
  /** Multiple only: names a tag's remove button for assistive technology. */
  removeTagLabel?: (text: string) => string;
  className?: string;
  /** Classes on the list's popover. */
  popoverClassName?: string;
  children: ReactNode | ((item: T) => ReactNode);
  ref?: Ref<HTMLDivElement>;
}

const defaultRemoveTagLabel = (text: string) => `Remove ${text}`;

export function ComboBox<T extends object, M extends ComboBoxSelectionMode = "single">({
  label,
  hint,
  placeholder,
  leadingIcon,
  size,
  emptyMessage = "No results",
  renderTag,
  tagColor,
  removeTagLabel = defaultRemoveTagLabel,
  className,
  popoverClassName,
  children,
  ref,
  ...props
}: ComboBoxProps<T, M>) {
  const direction = useDirection();
  const fieldRef = useRef<HTMLDivElement>(null);
  const fade = useScrollFade();
  const [fieldWidth, setFieldWidth] = useState<number>();
  const isMultiple = props.selectionMode === "multiple";

  useEffect(() => {
    const field = fieldRef.current;
    if (!field) return;
    const observer = new ResizeObserver(() => setFieldWidth(field.offsetWidth));
    observer.observe(field);
    return () => observer.disconnect();
  }, []);

  return (
    <SizeContext.Provider value={size ?? "medium"}>
      <AriaComboBox
        ref={ref}
        allowsEmptyCollection
        {...props}
        // Free text has nowhere to go among tags, and React Aria would empty
        // the selection when the field blurs with unmatched text in it.
        allowsCustomValue={isMultiple ? false : props.allowsCustomValue}
        className={cx("group flex flex-col gap-1", className)}
        onOpenChange={(isOpen, trigger) => {
          // Each opening starts the list at the top, so the fade starts hidden.
          if (isOpen) fade.reset();
          props.onOpenChange?.(isOpen, trigger);
        }}
      >
        {({ isOpen, isRequired, isInvalid, isDisabled, isReadOnly }) => {
          const toggle = (
            <AriaButton
              className={({ isFocusVisible }) =>
                cx(
                  "-m-1 flex shrink-0 cursor-pointer items-center justify-center rounded-md p-1 text-text-secondary outline-none",
                  isFocusVisible && "ring-2 ring-border-focus-ring",
                )
              }
            >
              <ChevronDownSmall className={cx("size-4 transition-transform duration-200 ease", isOpen && "rotate-180")} />
            </AriaButton>
          );

          return (
            <>
              {label ? <Label isRequired={isRequired}>{label}</Label> : null}
              {isMultiple ? (
                <TagField
                  fieldRef={fieldRef}
                  size={size}
                  placeholder={placeholder}
                  leadingIcon={leadingIcon}
                  renderTag={renderTag}
                  tagColor={tagColor}
                  removeTagLabel={removeTagLabel}
                  isLocked={isDisabled || isReadOnly}
                  isDisabled={isDisabled}
                  toggle={toggle}
                />
              ) : (
                <InputBase
                  groupRef={fieldRef}
                  size={size}
                  placeholder={placeholder}
                  leadingIcon={leadingIcon}
                  trailingAddon={toggle}
                />
              )}
              {hint ? <HintText isInvalid={isInvalid}>{hint}</HintText> : null}
              <AriaPopover
                triggerRef={fieldRef}
                dir={direction}
                offset={4}
                style={{ width: fieldWidth }}
                className={cx(MENU_POPOVER_SURFACE, MENU_POPOVER_COMPACT, "flex flex-col overflow-hidden p-0", popoverClassName)}
              >
                <div className="relative flex min-h-0 flex-col">
                  <AriaListBox
                    onScroll={fade.onScroll}
                    renderEmptyState={() => (
                      <div className={cx(MENU_ITEM_COMPACT, "text-body-medium text-text-tertiary")}>{emptyMessage}</div>
                    )}
                    className={cx(
                      MENU_ITEMS_CONTAINER,
                      // Six rows and half of the seventh, so a longer list
                      // reads as one that scrolls. Rows the keyboard scrolls
                      // to land clear of the top blur.
                      "max-h-[236px] min-h-0 scroll-pt-6 scroll-pb-1 overflow-y-auto overscroll-contain p-1",
                    )}
                  >
                    {children}
                  </AriaListBox>
                  <ScrollFade progress={fade.progress} />
                </div>
              </AriaPopover>
            </>
          );
        }}
      </AriaComboBox>
    </SizeContext.Provider>
  );
}

/* --------------------------------------------------------- multiple: field */

interface TagFieldProps<T extends object> {
  fieldRef: RefObject<HTMLDivElement | null>;
  size?: InputSize;
  placeholder?: string;
  leadingIcon?: IconComponent;
  renderTag?: (item: T, text: string) => ReactNode;
  tagColor?: ChipColor | ((item: T) => ChipColor | undefined);
  removeTagLabel: (text: string) => string;
  /** Disabled or read-only: tags stay, but cannot be removed. */
  isLocked: boolean;
  isDisabled: boolean;
  toggle: ReactNode;
}

/**
 * The multiple variant's field: Input's shell, grown to wrap a tag per pick
 * ahead of the input. Tags are 24px, so the shell's padding drops to keep
 * an empty or one-line field at Input's own height.
 */
function TagField<T extends object>({
  fieldRef,
  size = "medium",
  placeholder,
  leadingIcon: Leading,
  renderTag,
  tagColor,
  removeTagLabel,
  isLocked,
  isDisabled,
  toggle,
}: TagFieldProps<T>) {
  const state = useContext(AriaComboBoxStateContext);
  const inputRef = useRef<HTMLInputElement>(null);
  const selected: TagSource<T>[] = (state?.selectedItems ?? []).map((node) => ({
    key: node.key,
    text: node.textValue,
    item: (node.value as T | null | undefined) ?? null,
  }));
  const { tags, onExited } = useTagPresence(selected);
  const current = new Map(selected.map((source) => [source.key, source]));

  const remove = (key: Key) => {
    if (!state || isLocked) return;
    state.setValue(selected.map((source) => source.key).filter((selectedKey) => selectedKey !== key));
  };

  const hasTags = tags.length > 0;

  return (
    <AriaGroup
      ref={fieldRef}
      className={(fieldState) =>
        cx(
          inputFieldClassName(fieldState, size),
          "cursor-text items-start gap-2",
          size === "small" ? "h-auto min-h-8 py-1" : "py-1.5",
          isDisabled && "cursor-not-allowed",
        )
      }
      // The gaps between and after tags are the field too: a press there goes
      // to the input rather than nowhere.
      onMouseDown={(event) => {
        if (event.target instanceof Element && event.target.closest("input, button")) return;
        event.preventDefault();
        inputRef.current?.focus();
      }}
    >
      <div className="flex min-w-0 flex-1 items-start gap-1.5">
        {Leading ? <Leading className="my-0.5 size-5 shrink-0" aria-hidden /> : null}
        <div className="flex min-w-0 flex-1 flex-wrap items-center gap-1">
          {tags.map((tag) => {
            // A tag still selected shows its row as it is now; one on its way
            // out shows what it last held.
            const { text, item } = current.get(tag.key) ?? tag;
            const color = typeof tagColor === "function" ? (item != null ? tagColor(item) : undefined) : tagColor;
            return (
              <SelectedTag
                key={tag.key}
                tagKey={tag.key}
                isLeaving={tag.isLeaving}
                animatesIn={tag.animatesIn}
                onExited={onExited}
                onRemove={isLocked || tag.isLeaving ? undefined : remove}
                removeLabel={removeTagLabel(text)}
                color={color}
                isDisabled={isDisabled}
              >
                {renderTag && item != null ? renderTag(item, text) : <span className="truncate">{text}</span>}
              </SelectedTag>
            );
          })}
          <AriaInput
            ref={inputRef}
            placeholder={hasTags ? undefined : placeholder}
            onKeyDown={(event) => {
              // Backspace with nothing typed takes the last tag. Not on key
              // repeat, so holding it to clear the text stops at the tags.
              if (event.key !== "Backspace" || event.repeat || event.currentTarget.value !== "" || isLocked) return;
              const last = selected[selected.length - 1];
              if (last) remove(last.key);
            }}
            className={cx(inputElementClassName, "h-6 min-w-12 text-start", hasTags || !Leading ? "ps-1" : "ps-0")}
          />
        </div>
      </div>
      {/* The picks as one phrase, which React Aria has the input described by. */}
      <AriaComboBoxValue className="sr-only" />
      <div className="flex h-6 shrink-0 items-center">{toggle}</div>
    </AriaGroup>
  );
}

/* ---------------------------------------------------------- multiple: tags */

/** A selected row, as a tag needs it. */
interface TagSource<T> {
  key: Key;
  text: string;
  /** The row's object when the list is built from `items`, else null. */
  item: T | null;
}

interface PresentTag<T> extends TagSource<T> {
  /** Removed from the selection and playing its exit. */
  isLeaving: boolean;
  /** Picked after the field first rendered, so it plays an entrance. */
  animatesIn: boolean;
}

/**
 * The tags to render for a selection: its rows in the order they were picked,
 * plus any just removed, which stay in place until their exit has played.
 */
function useTagPresence<T>(selected: TagSource<T>[]) {
  const [tags, setTags] = useState<PresentTag<T>[]>(() =>
    selected.map((source) => ({ ...source, isLeaving: false, animatesIn: false })),
  );

  // Reconciled while rendering, and only when the set of keys has changed, so
  // rows rebuilt on every render do not loop it.
  const sources = new Map(selected.map((source) => [source.key, source]));
  const present = tags.filter((tag) => !tag.isLeaving);
  if (present.length !== sources.size || present.some((tag) => !sources.has(tag.key))) {
    const known = new Set(tags.map((tag) => tag.key));
    setTags([
      ...tags.map((tag) => ({ ...tag, ...sources.get(tag.key), isLeaving: !sources.has(tag.key) })),
      ...selected.filter((source) => !known.has(source.key)).map((source) => ({ ...source, isLeaving: false, animatesIn: true })),
    ]);
  }

  const onExited = useCallback((key: Key) => {
    setTags((current) => current.filter((tag) => !(tag.key === key && tag.isLeaving)));
  }, []);

  return { tags, onExited };
}

/** The gap-1 between tags, which a tag takes with it as it collapses. */
const TAG_GAP = 4;
const TAG_EASING = "cubic-bezier(0.2, 0, 0, 1)";

function tagKeyframes(width: number): Keyframe[] {
  return [
    { width: "0px", marginInlineEnd: `-${TAG_GAP}px`, opacity: 0, filter: "blur(2px)" },
    { width: `${width}px`, marginInlineEnd: "0px", opacity: 1, filter: "blur(0px)" },
  ];
}

/**
 * Plays a tag in (or, reversed, out) by its width, so its neighbours and the
 * input slide rather than jump. The pill inside is pinned to its full width
 * for the duration, so it is clipped by the collapsing wrapper instead of
 * re-truncating its text on every frame.
 */
function animateTag(wrapper: HTMLElement, direction: "in" | "out") {
  if (typeof wrapper.animate !== "function" || window.matchMedia("(prefers-reduced-motion: reduce)").matches) return null;
  const pill = wrapper.firstElementChild instanceof HTMLElement ? wrapper.firstElementChild : null;
  const unpin = () => {
    if (!pill) return;
    pill.style.width = "";
    pill.style.maxWidth = "";
  };
  // A tag unpicked mid-entrance (or picked again mid-exit) starts over from
  // its full width, not from wherever the last animation had it.
  for (const running of wrapper.getAnimations()) running.cancel();
  unpin();
  const width = wrapper.offsetWidth;
  if (pill) {
    pill.style.width = `${width}px`;
    pill.style.maxWidth = "none";
  }
  const keyframes = tagKeyframes(width);
  const animation = wrapper.animate(direction === "in" ? keyframes : keyframes.reverse(), {
    duration: direction === "in" ? 200 : 180,
    easing: TAG_EASING,
    fill: direction === "in" ? "none" : "forwards",
  });
  return { animation, unpin };
}

interface SelectedTagProps {
  tagKey: Key;
  isLeaving: boolean;
  animatesIn: boolean;
  onExited: (key: Key) => void;
  /** Omitted while the field is locked or the tag is already leaving. */
  onRemove?: (key: Key) => void;
  removeLabel: string;
  /** One of Chip's colour pairs; a neutral pill without it. */
  color?: ChipColor;
  isDisabled: boolean;
  children: ReactNode;
}

function SelectedTag({ tagKey, isLeaving, animatesIn, onExited, onRemove, removeLabel, color, isDisabled, children }: SelectedTagProps) {
  const ref = useRef<HTMLSpanElement>(null);

  useLayoutEffect(() => {
    const wrapper = ref.current;
    if (!wrapper || !animatesIn) return;
    const running = animateTag(wrapper, "in");
    if (!running) return;
    running.animation.finished.then(running.unpin, () => {});
    return () => {
      running.animation.cancel();
      running.unpin();
    };
  }, [animatesIn]);

  useLayoutEffect(() => {
    const wrapper = ref.current;
    if (!wrapper || !isLeaving) return;
    const running = animateTag(wrapper, "out");
    if (!running) {
      onExited(tagKey);
      return;
    }
    let isCurrent = true;
    running.animation.finished.then(() => {
      if (isCurrent) onExited(tagKey);
    }, () => {});
    // Picked again before it finished leaving: back to rest.
    return () => {
      isCurrent = false;
      running.animation.cancel();
      running.unpin();
    };
  }, [isLeaving, onExited, tagKey]);

  return (
    // overflow-hidden (not clip) is what lets a flex item collapse below its
    // content's width.
    <span ref={ref} className="inline-flex max-w-full shrink-0 overflow-hidden rounded-md">
      <span
        className={cx(
          "group/tag relative inline-flex h-6 max-w-full min-w-0 shrink-0 cursor-default items-center rounded-md px-1.5 text-body-2-medium",
          color ? CHIP_COLORS[color] : "bg-background-primary-default text-text-primary ring-1 ring-border-button-default ring-inset",
          onRemove && "pointer-coarse:pe-0.5",
          isDisabled && "opacity-50",
        )}
      >
        <span
          className={cx(
            "flex min-w-0 items-center gap-1 overflow-hidden",
            // On hover the label fades out under the remove button. A mask,
            // not a painted fade, so it holds on any tag colour, including
            // dark mode's translucent chips. The fade waits just past the
            // trailing edge and slides in, which a gradient alone cannot
            // animate.
            onRemove && [
              "[mask-image:linear-gradient(to_left,transparent_14px,black_26px)] [mask-size:calc(100%+26px)_100%] [mask-repeat:no-repeat]",
              "[mask-position:0_0] transition-[mask-position] duration-150 ease-out group-hover/tag:[mask-position:-26px_0]",
              "rtl:[mask-image:linear-gradient(to_right,transparent_14px,black_26px)] rtl:[mask-position:-26px_0] rtl:group-hover/tag:[mask-position:0_0]",
              "pointer-coarse:[mask-image:none]",
            ],
          )}
        >
          {children}
        </span>
        {onRemove ? (
          <button
            type="button"
            // Out of the tab order: by keyboard, Backspace takes the last tag
            // and the list unchecks any of them.
            tabIndex={-1}
            aria-label={removeLabel}
            // Keeps focus in the input, so the list stays open.
            onMouseDown={(event) => event.preventDefault()}
            onClick={() => onRemove(tagKey)}
            className={cx(
              "absolute inset-y-0 end-0 flex cursor-pointer items-center pe-1 text-current/60 opacity-0 outline-none",
              "transition-[opacity,color] duration-150 ease-out group-hover/tag:opacity-100 hover:text-current",
              // No hover on a touch screen: the button is always there, in the tag's own flow.
              "pointer-coarse:static pointer-coarse:ps-0.5 pointer-coarse:pe-0 pointer-coarse:opacity-100",
            )}
          >
            <RiCloseLine aria-hidden className="size-3.5" />
          </button>
        ) : null}
      </span>
    </span>
  );
}

/* -------------------------------------------------------------------- rows */

export interface ComboBoxItemProps extends Omit<AriaListBoxItemProps, "children"> {
  children?: ReactNode;
}

/**
 * A row in the list. Content is free-form: an avatar and a name, a flag and
 * a country. A single combobox marks the chosen row with a check at its end;
 * a multiple one leads every row with a checkbox.
 */
export function ComboBoxItem({ className, children, ...props }: ComboBoxItemProps) {
  const size = useContext(SizeContext);
  return (
    <AriaListBoxItem
      {...props}
      className={(state) =>
        cx(
          MENU_ITEM,
          MENU_ITEM_COMPACT,
          size === "small" ? "text-body-2-medium" : "text-body-medium",
          state.isFocused && MENU_ITEM_ACTIVE,
          state.isDisabled && "cursor-not-allowed text-text-disabled",
          typeof className === "function" ? className(state) : className,
        )
      }
    >
      {({ isSelected, selectionMode, isHovered, isFocused, isDisabled }) =>
        selectionMode === "multiple" ? (
          <>
            <CheckboxGlyph
              size={size === "small" ? "sm" : "md"}
              state={{ isSelected, isIndeterminate: false, isFocusVisible: false, isDisabled, isHovered: isHovered || isFocused }}
            />
            <span className="flex min-w-0 flex-1 items-center gap-2">{children}</span>
          </>
        ) : (
          <>
            <span className="flex min-w-0 flex-1 items-center gap-2">{children}</span>
            {isSelected ? <RiCheckLine className="size-4 shrink-0 text-accent-500" aria-hidden /> : null}
          </>
        )
      }
    </AriaListBoxItem>
  );
}

export interface ComboBoxSectionProps<T extends object> extends Omit<AriaListBoxSectionProps<T>, "className" | "children"> {
  /** Muted heading above the section's rows. */
  title?: ReactNode;
  className?: string;
  /** ComboBoxItems, or a React Aria Collection for a dynamic section. */
  children: ReactNode;
}

export function ComboBoxSection<T extends object>({ title, className, children, ...props }: ComboBoxSectionProps<T>) {
  return (
    <AriaListBoxSection {...props} className={cx("flex flex-col gap-1 [&:not(:first-child)]:pt-2", className)}>
      {title ? <AriaHeader className="px-2 pt-1 pb-0.5 text-body-2-medium text-text-tertiary">{title}</AriaHeader> : null}
      {children}
    </AriaListBoxSection>
  );
}
```

---

## 3. Paleta de comandos

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/command-palette |
| **Instalação** | `npx boardui@latest add command-palette` |
| **Registry JSON** | https://www.boardui.com/r/command-palette.json |

> Deixe cada página e ação a um atalho de distância: abra com ⌘K, digite algumas letras e pressione Enter.

### Uso

```tsx
import { useState } from "react";
import { RiFileAddLine, RiHome5Line, RiSettings3Line, RiUserAddLine } from "@remixicon/react";
import { Button } from "@/components/base/buttons/button";
import { CommandPalette, CommandPaletteItem, CommandPaletteSection } from "@/components/base/command-palette/command-palette";

export function Example() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <Button variant="secondary" onClick={() => setOpen(true)}>Search or run a command</Button>
      {/* ⌘K / Ctrl+K opens it from anywhere */}
      <CommandPalette isOpen={open} onOpenChange={setOpen} onAction={(key) => run(key)}>
        <CommandPaletteSection title="Suggestions">
          <CommandPaletteItem id="create" icon={RiFileAddLine} shortcut="⌘N">Create project</CommandPaletteItem>
          <CommandPaletteItem id="invite" icon={RiUserAddLine}>Invite teammates</CommandPaletteItem>
        </CommandPaletteSection>
        <CommandPaletteSection title="Navigation">
          <CommandPaletteItem id="dashboard" icon={RiHome5Line} description="Go to">Dashboard</CommandPaletteItem>
          <CommandPaletteItem id="settings" icon={RiSettings3Line} description="Go to">Settings</CommandPaletteItem>
        </CommandPaletteSection>
      </CommandPalette>
    </>
  );
}
```

### Código-fonte

```tsx
// components/base/command-palette/command-palette.tsx
"use client";

import { createContext, useCallback, useContext, useEffect, useLayoutEffect, useRef, useState } from "react";
import type { ComponentType, ReactNode } from "react";
import {
  Autocomplete as AriaAutocomplete,
  Button as AriaButton,
  Dialog as AriaDialog,
  Header as AriaHeader,
  Input as AriaInput,
  Menu as AriaMenu,
  MenuItem as AriaMenuItem,
  MenuSection as AriaMenuSection,
  Modal as AriaModal,
  ModalOverlay as AriaModalOverlay,
  SearchField as AriaSearchField,
  useFilter,
} from "react-aria-components";
import type { Key, MenuItemProps as AriaMenuItemProps } from "react-aria-components";
import { RiArrowDownLine, RiArrowUpLine, RiCloseCircleFill, RiCornerDownLeftLine, RiSearchLine } from "@remixicon/react";
import { Kbd } from "@/components/base/kbd/kbd";
import { useDirection } from "@/components/foundations/direction/direction";
import { ScrollFade, useScrollFade } from "@/components/foundations/scroll-fade/scroll-fade";
import { useTemplateCopy } from "@/components/foundations/template-copy/template-copy";
import { cx } from "@/utils/cx";

/**
 * Command palette — a searchable list of actions and destinations, opened
 * with ⌘K / Ctrl+K: jump to a page, run a command, find a record.
 *
 *   <CommandPalette isOpen={open} onOpenChange={setOpen}>
 *     <CommandPaletteSection title="Navigation">
 *       <CommandPaletteItem id="home" icon={RiHome5Line} onAction={…}>Dashboard</CommandPaletteItem>
 *     </CommandPaletteSection>
 *   </CommandPalette>
 *
 * Promoted from the docs site's component search: a black/20 scrim and a
 * compact radius/2xl panel 12vh from the top that fades in, lifts 10px and
 * sharpens from a 4px blur over 200ms; a 40px search row over 32px rows
 * (the 10px rows sit concentric 6px inside the 16px panel) in a scrolling
 * list with the shared progressive top blur; and a footer of key hints.
 * Every Kbd inside the panel, a custom footer's too, takes the lighter
 * `kbd-subtle-background` chip, since it sits on white and the hover grey
 * rather than on a grey search pill.
 *
 * Micro-motion while searching, in CSS so it adds no dependency: one
 * highlight glides between rows as the keys or the pointer move it, the list
 * eases to its new height as results come and go, rows that appear fade and
 * rise 4px in (`@starting-style`), and a clear button pops in once there is
 * a query. Reduced motion keeps every change and drops the movement.
 *
 * Built on React Aria's Autocomplete and Menu in a modal dialog, so the
 * input keeps focus while arrows move a virtual highlight through the list,
 * Enter runs the highlighted command, Escape clears the query and then
 * closes, and focus returns to wherever it was. Items filter by their text
 * with a locale-aware contains match; pass `filter={null}` and filter the
 * children yourself for custom ranking. The palette's own copy (label,
 * placeholder, empty state, hints) goes through `useTemplateCopy`, so a
 * TemplateCopyProvider translates it.
 */

type IconComponent = ComponentType<{ className?: string; "aria-hidden"?: boolean | "true" | "false" }>;

/** The highlighted row hands its element to the palette's gliding highlight, and takes it back. */
const HighlightContext = createContext<{ show: (row: HTMLElement) => void; release: (row: HTMLElement) => void } | null>(null);

function HighlightAnchor() {
  const highlight = useContext(HighlightContext);
  const ref = useRef<HTMLSpanElement>(null);
  useLayoutEffect(() => {
    const row = ref.current?.closest<HTMLElement>('[role="menuitem"]');
    if (!highlight || !row) return;
    highlight.show(row);
    return () => highlight.release(row);
  }, [highlight]);
  return <span ref={ref} hidden />;
}

export interface CommandPaletteProps {
  isOpen?: boolean;
  defaultOpen?: boolean;
  onOpenChange?: (isOpen: boolean) => void;
  /** Letter that opens and closes it with ⌘ / Ctrl. `false` turns the shortcut off. Default "k". */
  shortcut?: string | false;
  /** Accessible name of the dialog. Default "Command palette". */
  "aria-label"?: string;
  placeholder?: string;
  /** Controlled query. */
  inputValue?: string;
  onInputChange?: (value: string) => void;
  /** Match items against the query; `null` shows the children as given. Default: contains, ignoring case and accents. */
  filter?: ((textValue: string, inputValue: string) => boolean) | null;
  /** Called with the id of the item run from the keyboard or the pointer, after the palette closes. */
  onAction?: (key: Key) => void;
  /** Shown when nothing matches. */
  emptyState?: ReactNode;
  /** The hint row under the list; `false` hides it. */
  footer?: ReactNode | false;
  className?: string;
  children: ReactNode;
}

export function CommandPalette({
  isOpen: controlledOpen,
  defaultOpen = false,
  onOpenChange,
  shortcut = "k",
  "aria-label": ariaLabel = "Command palette",
  placeholder = "Type a command or search…",
  inputValue: controlledInput,
  onInputChange,
  filter,
  onAction,
  emptyState = "No results",
  footer,
  className,
  children,
}: CommandPaletteProps) {
  const direction = useDirection();
  const localize = useTemplateCopy();
  const label = localize(ariaLabel);
  const { contains } = useFilter({ sensitivity: "base" });
  const fade = useScrollFade();
  const [uncontrolledOpen, setUncontrolledOpen] = useState(defaultOpen);
  const [uncontrolledInput, setUncontrolledInput] = useState("");
  const isOpen = controlledOpen ?? uncontrolledOpen;
  const inputValue = controlledInput ?? uncontrolledInput;

  // The list frame eases between heights; the highlight is one element that
  // glides between rows. Both are written straight to the DOM, so a keystroke
  // or a scroll never re-renders the rows to move them.
  const frameRef = useRef<HTMLDivElement>(null);
  const listRef = useRef<HTMLDivElement>(null);
  const trackRef = useRef<HTMLDivElement>(null);
  const glowRef = useRef<HTMLDivElement>(null);
  const rowRef = useRef<HTMLElement | null>(null);
  const shownRef = useRef(false);

  const place = useCallback(() => {
    const glow = glowRef.current;
    const row = rowRef.current;
    if (!glow) return;
    if (!row || !row.isConnected) {
      glow.style.opacity = "0";
      shownRef.current = false;
      return;
    }
    const geometry = `translate(${row.offsetLeft}px, ${row.offsetTop}px)`;
    if (!shownRef.current) {
      // Appearing: land on the row, then fade in, rather than sliding in from the last spot.
      glow.style.transition = "none";
      glow.style.transform = geometry;
      glow.style.width = `${row.offsetWidth}px`;
      glow.style.height = `${row.offsetHeight}px`;
      void glow.offsetHeight;
      glow.style.transition = "";
    }
    glow.style.transform = geometry;
    glow.style.width = `${row.offsetWidth}px`;
    glow.style.height = `${row.offsetHeight}px`;
    glow.style.opacity = "1";
    shownRef.current = true;
  }, []);

  const resize = useCallback((animate: boolean) => {
    const frame = frameRef.current;
    if (!frame) return;
    // Measure the list at its natural height (capped by the frame's max-height),
    // then ease from the old height to it.
    const from = frame.style.height;
    frame.style.height = "auto";
    const to = `${frame.offsetHeight}px`;
    if (!animate || !from || from === to) {
      frame.style.height = to;
      return;
    }
    frame.style.height = from;
    void frame.offsetHeight;
    frame.style.height = to;
  }, []);

  const highlight = useRef({
    show: (row: HTMLElement) => {
      rowRef.current = row;
      place();
    },
    release: (row: HTMLElement) => {
      if (rowRef.current !== row) return;
      rowRef.current = null;
      place();
    },
  }).current;

  // Filtering can update the rows a commit after the query does, so follow the DOM.
  useLayoutEffect(() => {
    if (!isOpen) return;
    const list = listRef.current;
    if (!list) return;
    shownRef.current = false;
    resize(false);
    place();
    // React Aria fills the list a frame or two after the panel mounts. Until
    // the panel's 200ms entrance is over the list takes its height at once,
    // so the first open never grows from the empty state.
    let settled = false;
    const settle = window.setTimeout(() => {
      settled = true;
    }, 240);
    let frame = 0;
    const observer = new MutationObserver(() => {
      cancelAnimationFrame(frame);
      frame = requestAnimationFrame(() => {
        resize(settled);
        place();
      });
    });
    observer.observe(list, { childList: true, subtree: true });
    return () => {
      observer.disconnect();
      cancelAnimationFrame(frame);
      window.clearTimeout(settle);
    };
  }, [isOpen, place, resize]);

  const setOpen = (next: boolean) => {
    setUncontrolledOpen(next);
    onOpenChange?.(next);
    if (next) {
      // Every opening starts fresh: an empty query and the list at its top.
      setUncontrolledInput("");
      onInputChange?.("");
      fade.reset();
    }
  };

  useEffect(() => {
    if (shortcut === false) return;
    const onKeyDown = (event: KeyboardEvent) => {
      if (!(event.metaKey || event.ctrlKey) || event.key.toLowerCase() !== shortcut.toLowerCase()) return;
      event.preventDefault();
      setOpen(!isOpen);
    };
    window.addEventListener("keydown", onKeyDown);
    return () => window.removeEventListener("keydown", onKeyDown);
  });

  return (
    <AriaModalOverlay
      isOpen={isOpen}
      onOpenChange={setOpen}
      isDismissable
      dir={direction}
      className="group/palette fixed inset-x-0 top-0 z-100 flex h-(--visual-viewport-height) items-start justify-center px-4 pt-[12vh]"
    >
      <div
        aria-hidden
        className="absolute inset-0 bg-black/20 transition-opacity duration-150 ease-out group-data-[entering]/palette:opacity-0 group-data-[exiting]/palette:opacity-0"
      />
      <AriaModal
        className={cx(
          "relative flex max-h-[min(520px,76vh)] w-full max-w-[520px] flex-col outline-none",
          "transition-[opacity,translate,scale,filter] duration-200 ease-out",
          "data-[entering]:opacity-0 data-[exiting]:opacity-0",
          "motion-safe:data-[entering]:translate-y-2.5 motion-safe:data-[entering]:scale-[0.98] motion-safe:data-[entering]:blur-[4px]",
          "motion-safe:data-[exiting]:translate-y-2 motion-safe:data-[exiting]:scale-[0.98] motion-safe:data-[exiting]:blur-[3px]",
        )}
      >
        <AriaDialog
          aria-label={label}
          className={cx(
            "flex min-h-0 flex-1 flex-col overflow-clip rounded-2xl border border-border-button-default bg-background-primary-default shadow-sidebar outline-none",
            "[--color-kbd-background:var(--color-kbd-subtle-background)]",
            className,
          )}
        >
          <AriaAutocomplete
            inputValue={inputValue}
            onInputChange={(value) => {
              setUncontrolledInput(value);
              onInputChange?.(value);
            }}
            filter={filter === null ? undefined : filter ?? contains}
          >
            <AriaSearchField
              aria-label={label}
              autoFocus
              className="group/search flex h-10 shrink-0 items-center gap-2.5 border-b border-separator-border ps-3.5 pe-2.5"
            >
              <RiSearchLine
                className="size-4 shrink-0 text-foreground-icon-secondary transition-colors duration-150 group-data-[empty]/search:text-foreground-icon-tertiary"
                aria-hidden
              />
              <AriaInput
                placeholder={localize(placeholder)}
                className="min-w-0 flex-1 bg-transparent text-body-medium text-text-primary outline-none placeholder:text-text-tertiary [&::-webkit-search-cancel-button]:hidden"
              />
              <AriaButton
                aria-label={localize("Clear search")}
                className={cx(
                  "flex size-5 shrink-0 cursor-pointer items-center justify-center rounded-full text-foreground-icon-tertiary outline-none",
                  "transition-[opacity,scale,color] duration-150 ease-out hover:text-foreground-icon-secondary",
                  "focus-visible:ring-2 focus-visible:ring-border-focus-ring",
                  "group-data-[empty]/search:pointer-events-none group-data-[empty]/search:opacity-0 motion-safe:group-data-[empty]/search:scale-50",
                )}
              >
                <RiCloseCircleFill className="size-4" aria-hidden />
              </AriaButton>
            </AriaSearchField>
            <div
              ref={frameRef}
              className="relative flex min-h-0 flex-col transition-[height] duration-200 ease-out motion-reduce:transition-none"
            >
              {/* The highlight rides a track that follows the list's scroll,
                  behind the transparent list. */}
              <div aria-hidden className="pointer-events-none absolute inset-0 overflow-hidden">
                <div ref={trackRef} className="absolute inset-x-0 top-0">
                  <div
                    ref={glowRef}
                    className="absolute top-0 left-0 rounded-2lg bg-dropdown-item-hover-background opacity-0 transition-[transform,height,width,opacity] duration-150 ease-out motion-reduce:transition-none"
                  />
                </div>
              </div>
              <HighlightContext.Provider value={highlight}>
                <AriaMenu
                  ref={listRef}
                  aria-label={label}
                  onScroll={(event) => {
                    fade.onScroll(event);
                    if (trackRef.current) trackRef.current.style.transform = `translateY(${-event.currentTarget.scrollTop}px)`;
                  }}
                  onAction={(key) => {
                    setOpen(false);
                    onAction?.(key);
                  }}
                  renderEmptyState={() => (
                    <div className="flex min-h-28 flex-col items-center justify-center gap-1 px-4 text-center text-body-medium text-text-tertiary transition-[opacity,translate] duration-200 ease-out starting:translate-y-1 starting:opacity-0">
                      {localize(emptyState)}
                    </div>
                  )}
                  className="relative flex min-h-0 flex-1 flex-col gap-0.5 overflow-y-auto overscroll-contain p-1.5 outline-none [scrollbar-width:thin]"
                >
                  {children}
                </AriaMenu>
              </HighlightContext.Provider>
              <ScrollFade progress={fade.progress} />
            </div>
          </AriaAutocomplete>
          {footer === false ? null : (
            <div className="flex h-9 shrink-0 items-center justify-between gap-3 border-t border-separator-border px-3.5 text-body-2-regular text-text-tertiary">
              {localize(
                footer ?? (
                  <>
                    <span className="flex items-center gap-1.5">
                      <Kbd aria-label="Arrow up">
                        <RiArrowUpLine className="size-3" aria-hidden />
                      </Kbd>
                      <Kbd aria-label="Arrow down">
                        <RiArrowDownLine className="size-3" aria-hidden />
                      </Kbd>
                      Navigate
                    </span>
                    <span className="flex items-center gap-1.5">
                      <Kbd aria-label="Enter">
                        <RiCornerDownLeftLine className="size-3" aria-hidden />
                      </Kbd>
                      Select
                    </span>
                  </>
                ),
              )}
            </div>
          )}
        </AriaDialog>
      </AriaModal>
    </AriaModalOverlay>
  );
}

export interface CommandPaletteItemProps extends Omit<AriaMenuItemProps, "children" | "className"> {
  /** Remix Icon before the label. */
  icon?: IconComponent;
  /** Muted text at the end of the row, e.g. the section or a path. */
  description?: ReactNode;
  /** Keyboard shortcut shown at the end of the row, e.g. "⌘N". */
  shortcut?: string;
  className?: string;
  children: ReactNode;
}

export function CommandPaletteItem({ icon: Icon, description, shortcut, className, children, ...props }: CommandPaletteItemProps) {
  return (
    <AriaMenuItem
      {...props}
      textValue={props.textValue ?? (typeof children === "string" ? children : undefined)}
      className={cx(
        // The highlight is the palette's gliding layer behind the list, so rows stay transparent.
        "flex w-full shrink-0 cursor-pointer items-center gap-2.5 rounded-2lg px-2 py-1.5 text-start outline-none",
        "transition-[opacity,translate] duration-200 ease-out starting:opacity-0 motion-safe:starting:translate-y-1",
        "data-[disabled]:cursor-not-allowed data-[disabled]:opacity-50",
        className,
      )}
    >
      {({ isFocused }) => (
        <>
          {isFocused ? <HighlightAnchor /> : null}
          <span className="flex min-w-0 flex-1 items-center gap-2.5">
            {Icon ? <Icon className="size-4 shrink-0 text-foreground-icon-secondary" aria-hidden /> : null}
            <span className="flex min-w-0 items-center gap-2 truncate text-body-medium text-text-primary">{children}</span>
          </span>
          {description ? <span className="shrink-0 text-body-2-regular text-text-tertiary">{description}</span> : null}
          {shortcut ? <Kbd>{shortcut}</Kbd> : null}
        </>
      )}
    </AriaMenuItem>
  );
}

export interface CommandPaletteSectionProps {
  /** Muted heading above the section's items. */
  title?: ReactNode;
  className?: string;
  children: ReactNode;
}

export function CommandPaletteSection({ title, className, children }: CommandPaletteSectionProps) {
  return (
    <AriaMenuSection className={cx("flex flex-col gap-0.5 [&:not(:first-child)]:pt-1.5", className)}>
      {title ? (
        <AriaHeader className="px-2 pt-1 pb-0.5 text-body-2-medium text-text-tertiary transition-opacity duration-200 ease-out starting:opacity-0">
          {title}
        </AriaHeader>
      ) : null}
      {children}
    </AriaMenuSection>
  );
}
```

---

## 4. Seletor de data

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/date-picker |
| **Instalação** | `npx boardui@latest add date-range-picker` |
| **Registry JSON** | https://www.boardui.com/r/date-range-picker.json |

> Um seletor de intervalo de datas de dois meses construído no RangeCalendar do React Aria. Uma barra lateral de seleção rápida (Hoje, semana passada, este mês, etc.), dois meses adjacentes, e um rodapé com um intervalo de data editável e Cancelar/Aplicar - o calendário só commite um novo intervalo uma vez Aplicado é pressionado. Uma variante de data única (abaixo) compartilha o mesmo painel de mês, renderização de célula dia e chip editável.

### Uso

```tsx
import { DateRangePicker } from "@/components/base/date-picker/date-range-picker";

export function Example() {
  return <DateRangePicker aria-label="Trip dates" />;
}
```

### Código-fonte (`shared.tsx`)

```tsx
// components/base/date-picker/shared.tsx
"use client";

import { useEffect, useState, useContext } from "react";
import {
  Button as RACButton,
  CalendarCell,
  CalendarGrid,
  CalendarGridBody,
  CalendarGridHeader,
  CalendarHeaderCell,
  CalendarStateContext,
  RangeCalendarStateContext,
} from "react-aria-components";
import type { CalendarCellRenderProps } from "react-aria-components";
import { CalendarDate, getLocalTimeZone } from "@internationalized/date";
import { cx } from "@/utils/cx";

/**
 * Shared building blocks for the base/date-picker family - `DateRangePicker`
 * (dual-month, node 3871:5738) and `DatePicker` (single-month, node
 * 3879:6708) are the same visual system (month panel, day cell, editable
 * date chip) around two different react-aria-components roots
 * (`RangeCalendar` vs `Calendar`). Keeping the pieces here means a Figma
 * fidelity fix only has to happen once.
 */

/** Exact paths from Figma's month-nav chevrons (node 3869:5461 / 3869:5528) - a
 *  16×16 glyph, 2px round-capped stroke, mirrored around x=8. */
export function ChevronLeft16({ className }: { className?: string }) {
  return (
    <svg width="16" height="16" viewBox="0 0 16 16" fill="none" className={className} aria-hidden>
      <path
        d="M9 4L5.70711 7.29289C5.31658 7.68342 5.31658 8.31658 5.70711 8.70711L9 12"
        stroke="currentColor"
        strokeWidth="2"
        strokeLinecap="round"
      />
    </svg>
  );
}

export function ChevronRight16({ className }: { className?: string }) {
  return (
    <svg width="16" height="16" viewBox="0 0 16 16" fill="none" className={className} aria-hidden>
      <path
        d="M7 4L10.2929 7.29289C10.6834 7.68342 10.6834 8.31658 10.2929 8.70711L7 12"
        stroke="currentColor"
        strokeWidth="2"
        strokeLinecap="round"
      />
    </svg>
  );
}

export function formatTriggerDate(date: CalendarDate) {
  return new Intl.DateTimeFormat(undefined, { month: "short", day: "numeric", year: "numeric" }).format(
    date.toDate(getLocalTimeZone()),
  );
}

export function formatChipDate(date: CalendarDate) {
  return `${String(date.day).padStart(2, "0")}/${String(date.month).padStart(2, "0")}/${date.year}`;
}

/** Parses the chip's own "DD/MM/YYYY" format back into a CalendarDate, or
 *  null if the text isn't a valid date (out-of-range day/month is rejected
 *  up front; CalendarDate itself constrains impossible day-in-month combos
 *  like Feb 30). */
export function parseChipDate(text: string): CalendarDate | null {
  const match = /^(\d{1,2})\/(\d{1,2})\/(\d{4})$/.exec(text.trim());
  if (!match) return null;
  const day = Number(match[1]);
  const month = Number(match[2]);
  const year = Number(match[3]);
  if (month < 1 || month > 12 || day < 1 || day > 31) return null;
  return new CalendarDate(year, month, day);
}

export function DayCell(props: CalendarCellRenderProps & { isRange: boolean }) {
  const { date, formattedDate, isSelected, isSelectionStart, isSelectionEnd, isHovered, isFocusVisible, isDisabled, isOutsideMonth, isRange } = props;

  if (isOutsideMonth) {
    return <div className="size-8" />;
  }

  const dayOfWeek = date.toDate(getLocalTimeZone()).getDay(); // 0 = Sun ... 6 = Sat

  // A plain (non-range) Calendar never sets isSelectionStart/isSelectionEnd -
  // those are range-only concepts, so they stay false even for the one
  // selected day. Without isRange, that day would fall through to the
  // "middle of a range" backdrop path instead of rendering as its own pill.
  const isSingleDay = isRange ? isSelectionStart && isSelectionEnd : isSelected;
  const isEdge = isRange ? isSelectionStart || isSelectionEnd : isSelected;

  // Cells sit 12px apart (Figma's row/column gap). A selected range should
  // still read as one continuous band, so the background bridges that gap by
  // extending half of it (6px) toward each selected neighbor - never past
  // the first/last column of a row, where there's no neighbor to bridge to.
  // Only meaningful for a RangeCalendar; a plain Calendar never bridges.
  const extendLeft = isRange && isSelected && !isSelectionStart && dayOfWeek !== 0;
  const extendRight = isRange && isSelected && !isSelectionEnd && dayOfWeek !== 6;

  // The blue backgrounds fade in/out on opacity instead of popping instantly.
  // Both layers always render (geometry computed regardless of selection) so
  // toggling opacity is a plain CSS transition, not a mount/unmount - that
  // keeps ~70 cells worth of range changes cheap and reliably animated.
  // border-radius rides the same transition as opacity: the rounding classes
  // still flip instantly on deselect (the shape a cell "should" have has no
  // in-between state), but transitioning the property means it eases toward
  // square in sync with the fade instead of snapping to square immediately
  // while the color is still visible.
  return (
    <div className="relative size-8">
      <span
        aria-hidden
        className={cx(
          "absolute inset-y-0 bg-date-range-background transition-[opacity,border-radius] duration-100 ease-out",
          isSelectionStart ? "left-1/2" : extendLeft ? "-left-1.5" : "left-0",
          isSelectionEnd ? "right-1/2" : extendRight ? "-right-1.5" : "right-0",
          !isSelectionStart && dayOfWeek === 0 && "rounded-l-lg",
          !isSelectionEnd && dayOfWeek === 6 && "rounded-r-lg",
          isSelected && !isSingleDay ? "opacity-100" : "opacity-0",
        )}
      />
      <div
        className={cx(
          "relative flex size-8 items-center justify-center rounded-lg outline-none",
          !isSelected && isHovered && "bg-background-secondary-hover",
          "transition-colors duration-100 ease-out",
          isFocusVisible && "ring-2 ring-inset ring-border-focus-ring",
        )}
      >
        <span
          aria-hidden
          className={cx(
            "absolute inset-0 bg-date-range-edge-background transition-[opacity,border-radius] duration-100 ease-out",
            isSingleDay && "rounded-lg",
            isSelectionStart && !isSingleDay && "rounded-l-lg",
            isSelectionEnd && !isSingleDay && "rounded-r-lg",
            isEdge ? "opacity-100" : "opacity-0",
          )}
        />
        <span className={cx("relative text-body-medium text-text-primary", isDisabled && "text-text-tertiary")}>
          {formattedDate}
        </span>
      </div>
    </div>
  );
}

export function MonthPanel({ offset, showPrev, showNext }: { offset: number; showPrev?: boolean; showNext?: boolean }) {
  // Works inside either a RangeCalendar (DateRangePicker) or a plain Calendar
  // (DatePicker) - exactly one of these contexts is non-null depending on
  // which root rendered it, and both expose the same `visibleRange` shape.
  const rangeState = useContext(RangeCalendarStateContext);
  const singleState = useContext(CalendarStateContext);
  const state = rangeState ?? singleState;
  const isRange = rangeState != null;
  const panelDate = state ? state.visibleRange.start.add({ months: offset }) : null;
  const title = panelDate
    ? new Intl.DateTimeFormat(undefined, { month: "long", year: "numeric" }).format(panelDate.toDate(getLocalTimeZone()))
    : "";

  return (
    <div className="w-[326px] shrink-0 rounded-2xl bg-background-primary-default p-[15px] shadow-xs">
      <div className="flex flex-col gap-5">
        <div className="flex items-center justify-between">
          {showPrev ? (
            <RACButton
              slot="previous"
              className="flex size-4 cursor-pointer items-center justify-center rounded-[3px] text-text-secondary outline-none transition-colors duration-150 ease hover:bg-background-secondary-hover"
            >
              <ChevronLeft16 />
            </RACButton>
          ) : (
            <span className="size-4" aria-hidden />
          )}
          <span className="flex-1 text-center text-body-medium text-text-primary">{title}</span>
          {showNext ? (
            <RACButton
              slot="next"
              className="flex size-4 cursor-pointer items-center justify-center rounded-[3px] text-text-secondary outline-none transition-colors duration-150 ease hover:bg-background-secondary-hover"
            >
              <ChevronRight16 />
            </RACButton>
          ) : (
            <span className="size-4" aria-hidden />
          )}
        </div>
        <CalendarGrid
          offset={{ months: offset }}
          weekdayStyle="short"
          className="-m-3 self-start border-separate outline-none"
          style={{ borderSpacing: "12px 12px" }}
        >
          <CalendarGridHeader>
            {(day) => (
              <CalendarHeaderCell className="size-6 pb-0 text-center text-body-medium text-text-secondary">
                {day.slice(0, 2)}
              </CalendarHeaderCell>
            )}
          </CalendarGridHeader>
          <CalendarGridBody>
            {(date) => (
              <CalendarCell date={date} className="p-0 outline-none">
                {(cellProps) => <DayCell {...cellProps} isRange={isRange} />}
              </CalendarCell>
            )}
          </CalendarGridBody>
        </CalendarGrid>
      </div>
    </div>
  );
}

/** One editable "DD/MM/YYYY" chip. Keeps its own draft text while typing so
 *  the field doesn't reformat on every keystroke; commits on blur/Enter,
 *  reverting to the last valid value if the text doesn't parse. */
export function DateChipInput({
  date,
  label,
  onCommit,
}: {
  date: CalendarDate;
  label: string;
  onCommit: (date: CalendarDate) => void;
}) {
  const formatted = formatChipDate(date);
  const [text, setText] = useState(formatted);

  useEffect(() => {
    setText(formatted);
  }, [formatted]);

  const commit = () => {
    const parsed = parseChipDate(text);
    if (parsed) {
      onCommit(parsed);
    } else {
      setText(formatted);
    }
  };

  return (
    <input
      type="text"
      inputMode="numeric"
      value={text}
      onChange={(event) => setText(event.target.value)}
      onBlur={commit}
      onKeyDown={(event) => {
        if (event.key === "Enter") event.currentTarget.blur();
        if (event.key === "Escape") setText(formatted);
      }}
      aria-label={label}
      className="w-[104px] rounded-2lg border border-border-button-default bg-background-primary-default px-2 py-2 text-body-medium text-text-primary shadow-xs outline-none transition-colors duration-100 ease-out focus-visible:border-border-button-active"
    />
  );
}

/** Shared trigger-button chrome for both pickers (Figma's "Primary" button -
 *  calendar icon + formatted-value text, white surface, radius/2lg). */
export const triggerButtonClassName = cx(
  "inline-flex cursor-pointer items-center gap-0.5 rounded-2lg border border-border-button-default bg-background-primary-default p-2 shadow-xs outline-none",
  "transition-[background-color,border-color,box-shadow] duration-150 ease",
  "hover:bg-background-primary-hover hover:border-border-button-hover",
  "focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-border-focus-ring",
  "disabled:cursor-not-allowed disabled:bg-background-primary-disabled disabled:text-text-tertiary disabled:shadow-none",
);

/** Shared popover chrome (Figma's rounded/3xl, background/secondary/default
 *  "Calendar component" surface) for both pickers. */
export const popoverClassName = cx(
  "origin-top rounded-3xl bg-background-secondary-default shadow-dropdown",
  "transition duration-150 ease-out",
  "data-[entering]:opacity-0 data-[entering]:scale-95 data-[entering]:blur-[2px]",
  "data-[exiting]:opacity-0 data-[exiting]:scale-95 data-[exiting]:blur-[2px]",
);
```

---

## 5. Gaveta

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/drawer |
| **Instalação** | `npx boardui@latest add drawer` |
| **Registry JSON** | https://www.boardui.com/r/drawer.json |

> Deslize um painel de qualquer borda da tela para filtros, detalhes e painéis, sem sair da página.

### Uso

```tsx
import { useState } from "react";
import { RiUserSmileLine } from "@remixicon/react";
import { Avatar } from "@/components/base/avatar/avatar";
import { Chip } from "@/components/base/badges/chip";
import { Counter } from "@/components/base/badges/counter";
import { Button } from "@/components/base/buttons/button";
import { Drawer, DrawerBody, DrawerFooter, DrawerHeader, DrawerTrigger } from "@/components/base/drawer/drawer";
import { SegmentedControl, SegmentedControlItem } from "@/components/base/segmented-control/segmented-control";

const stats = [
  { value: "9B", label: "Lifetime tokens" },
  { value: "562.7M", label: "Peak tokens" },
  { value: "12h 54m", label: "Longest task" },
  { value: "62 days", label: "Top streak" },
];

export function Example() {
  const [period, setPeriod] = useState("weekly");

  return (
    <DrawerTrigger>
      <Button variant="secondary" leadingIcon={RiUserSmileLine}>View profile</Button>
      <Drawer>
        {({ close }) => (
          <>
            <DrawerHeader title="Contributor" />
            <DrawerBody>
              <div className="flex flex-col gap-5">
                {/* Cover, 8px in from the panel so it runs wider than the content */}
                <div className="relative -mx-2 mb-7">
                  <div className="h-24 overflow-hidden rounded-2xl bg-background-tertiary-default">
                    <img src="/cover.jpg" alt="" className="size-full object-cover" />
                  </div>
                  <Avatar
                    initials="M"
                    color="neutral"
                    className="absolute start-2 -bottom-7 size-14 text-title-2-medium ring-4 ring-background-full"
                  />
                </div>

                <div className="flex flex-col gap-0.5">
                  <p className="text-headline-medium text-text-primary">Mertcan Esmergül</p>
                  <div className="flex items-center gap-1.5">
                    <span className="text-body-regular text-text-secondary">@sitenley</span>
                    <Counter color="neutral">PRO</Counter>
                  </div>
                </div>

                <div className="flex flex-col gap-2">
                  <div className="flex flex-col gap-0.5">
                    <p className="text-body-medium text-text-secondary">Contributions this year</p>
                    <div className="flex items-center gap-2">
                      <p className="text-title-1-medium text-text-primary tabular-nums">$7,462</p>
                      <Chip variant="bold" color="purple">+14.8%</Chip>
                    </div>
                  </div>
                  <div className="grid grid-cols-2 gap-2">
                    {stats.map((stat) => (
                      <div key={stat.label} className="flex min-w-0 flex-col rounded-2lg bg-background-secondary-default p-2.5">
                        <p className="truncate text-body-medium text-text-primary">{stat.value}</p>
                        <p className="truncate text-body-2-medium text-text-secondary">{stat.label}</p>
                      </div>
                    ))}
                  </div>
                </div>

                <div className="flex flex-col gap-2.5">
                  <div className="flex items-center justify-between ps-0.5">
                    <p className="text-body-2-medium text-text-secondary">Activity</p>
                    <SegmentedControl
                      variant="plain"
                      aria-label="Activity period"
                      selectedKeys={[period]}
                      onSelectionChange={(keys) => {
                        const next = [...(keys as Set<string>)][0];
                        if (next) setPeriod(next);
                      }}
                    >
                      <SegmentedControlItem id="weekly">Weekly</SegmentedControlItem>
                      <SegmentedControlItem id="monthly">Monthly</SegmentedControlItem>
                      <SegmentedControlItem id="yearly">Yearly</SegmentedControlItem>
                    </SegmentedControl>
                  </div>
                  {/* The preview shows the heatmap from the Pro contributions-card here:
                      <ContributionsGrid key={period} columns={22} animateIn /> */}
                </div>
              </div>
            </DrawerBody>
            <DrawerFooter>
              <Button variant="secondary" onClick={close}>Message</Button>
              <Button onClick={close}>Open full profile</Button>
            </DrawerFooter>
          </>
        )}
      </Drawer>
    </DrawerTrigger>
  );
}
```

### Código-fonte

```tsx
// components/base/drawer/drawer.tsx
"use client";

import type { ReactNode } from "react";
import { Modal as AriaModal, ModalOverlay as AriaModalOverlay } from "react-aria-components";
import type { DialogRenderProps, ModalOverlayProps } from "react-aria-components";
import {
  ModalBody,
  ModalDialog,
  ModalFooter,
  ModalHeader,
  ModalTrigger,
} from "@/components/base/modal/modal";
import { useDirection } from "@/components/foundations/direction/direction";
import { cx, sortCx } from "@/utils/cx";

/**
 * Drawer — a panel that slides in from an edge of the screen over a dimmed
 * page. It is Modal's sibling on the same React Aria ModalOverlay, so focus
 * is trapped and returns to the trigger, the page stops scrolling, and
 * Escape or a press on the backdrop closes it. The header, body, footer,
 * and trigger are Modal's, re-exported under Drawer names.
 *
 *   <DrawerTrigger>
 *     <Button>Filters</Button>
 *     <Drawer placement="end">
 *       {({ close }) => (
 *         <>
 *           <DrawerHeader title="Filters" />
 *           <DrawerBody>…</DrawerBody>
 *           <DrawerFooter>…</DrawerFooter>
 *         </>
 *       )}
 *     </Drawer>
 *   </DrawerTrigger>
 *
 * The panel floats 12px inside the viewport (8px on phones) at radius/3xl,
 * the same surface as Modal and the floating sidebar. `start` and `end`
 * follow the reading direction, so an end drawer opens from the left in RTL.
 *
 * Motion: the panel slides in from past its edge and sharpens from a 4px
 * blur over 300ms on the iOS sheet curve (Modal's timing), and slides back
 * out the same way; the black/40 backdrop fades with it. Reduced motion
 * swaps the slide for a fade.
 */

export type DrawerPlacement = "start" | "end" | "top" | "bottom";
export type DrawerSize = "sm" | "md" | "lg";

const styles = sortCx({
  overlay: "group/drawer fixed inset-x-0 top-0 z-100 flex h-(--visual-viewport-height) p-2 sm:p-3",
  backdrop: [
    "absolute inset-0 bg-black/40",
    "transition-opacity duration-300 ease-out",
    "group-data-[entering]/drawer:opacity-0 group-data-[exiting]/drawer:opacity-0",
  ].join(" "),
  modal: [
    "relative flex w-full flex-col outline-none",
    "transform-gpu transition-[translate,filter,opacity] duration-300 ease-[cubic-bezier(0.32,0.72,0,1)]",
    "motion-safe:data-[entering]:blur-[4px] motion-safe:data-[exiting]:blur-[4px]",
    "motion-reduce:data-[entering]:opacity-0 motion-reduce:data-[exiting]:opacity-0",
  ].join(" "),
  dialog: "flex-1",
  // Each panel starts 24px past its edge (the 12px inset plus its shadow),
  // so no sliver of it shows before it moves. Literal per edge and direction
  // so Tailwind can see every class.
  placement: {
    end: {
      overlay: "justify-end",
      modal: [
        "h-full",
        "motion-safe:ltr:data-[entering]:translate-x-[calc(100%+24px)] motion-safe:ltr:data-[exiting]:translate-x-[calc(100%+24px)]",
        "motion-safe:rtl:data-[entering]:-translate-x-[calc(100%+24px)] motion-safe:rtl:data-[exiting]:-translate-x-[calc(100%+24px)]",
      ].join(" "),
    },
    start: {
      overlay: "justify-start",
      modal: [
        "h-full",
        "motion-safe:ltr:data-[entering]:-translate-x-[calc(100%+24px)] motion-safe:ltr:data-[exiting]:-translate-x-[calc(100%+24px)]",
        "motion-safe:rtl:data-[entering]:translate-x-[calc(100%+24px)] motion-safe:rtl:data-[exiting]:translate-x-[calc(100%+24px)]",
      ].join(" "),
    },
    bottom: {
      overlay: "items-end",
      modal: "max-h-[85%] motion-safe:data-[entering]:translate-y-[calc(100%+24px)] motion-safe:data-[exiting]:translate-y-[calc(100%+24px)]",
    },
    top: {
      overlay: "items-start",
      modal: "max-h-[85%] motion-safe:data-[entering]:-translate-y-[calc(100%+24px)] motion-safe:data-[exiting]:-translate-y-[calc(100%+24px)]",
    },
  },
  // Side drawers only; top and bottom drawers span the screen.
  size: {
    sm: "max-w-[320px]",
    md: "max-w-[400px]",
    lg: "max-w-[600px]",
  },
});

export interface DrawerProps extends Omit<ModalOverlayProps, "children" | "className" | "style"> {
  /** The edge the panel slides in from. `start` and `end` follow the reading direction. */
  placement?: DrawerPlacement;
  /** Width of a start or end drawer: 320, 400 (default), or 600px. */
  size?: DrawerSize;
  /** Accessible name when the content has no DrawerHeader title. */
  "aria-label"?: string;
  /** Classes on the panel surface. */
  className?: string;
  /** Classes on the full-screen overlay. */
  overlayClassName?: string;
  children: ReactNode | ((renderProps: DialogRenderProps) => ReactNode);
}

export function Drawer({
  placement = "end",
  size = "md",
  "aria-label": ariaLabel,
  className,
  overlayClassName,
  isDismissable = true,
  children,
  ...props
}: DrawerProps) {
  const direction = useDirection();
  const edge = styles.placement[placement];
  const side = placement === "start" || placement === "end";

  return (
    <AriaModalOverlay
      {...props}
      dir={direction}
      isDismissable={isDismissable}
      className={cx(styles.overlay, edge.overlay, overlayClassName)}
    >
      <div aria-hidden className={styles.backdrop} />
      <AriaModal className={cx(styles.modal, edge.modal, side && styles.size[size])}>
        <ModalDialog aria-label={ariaLabel} className={cx(styles.dialog, className)}>
          {children}
        </ModalDialog>
      </AriaModal>
    </AriaModalOverlay>
  );
}

export {
  ModalBody as DrawerBody,
  ModalFooter as DrawerFooter,
  ModalHeader as DrawerHeader,
  ModalTrigger as DrawerTrigger,
};
export type {
  ModalBodyProps as DrawerBodyProps,
  ModalHeaderProps as DrawerHeaderProps,
  ModalTriggerProps as DrawerTriggerProps,
} from "@/components/base/modal/modal";
```

---

## 6. Menu suspenso

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/dropdown |
| **Instalação** | `npx boardui@latest add dropdown` |
| **Registry JSON** | https://www.boardui.com/r/dropdown.json |

> Um menu popover composable construído no React Aria - onde o Select escolhe um valor no gatilho, o Dropdown é um painel de forma livre de linhas de ação agrupadas com a superfície do BoardUI (rádio 16, sombra dropdown) e a escala de 150ms + borrão aparecem animação. A mesma receita atrás da equipe da barra lateral do painel e menus de contas e o menu de adição do compositor de chat de IA.

### Uso

```tsx
import { useState } from "react";
import { RiAddLine, RiAttachment2, RiFocus3Line, RiListCheck3 } from "@remixicon/react";
import {
  Dropdown,
  DropdownGroup,
  DropdownItem,
  DropdownPopover,
  DropdownTrigger,
} from "@/components/base/dropdown/dropdown";
import { cx } from "@/utils/cx";

const ROWS = [
  { icon: RiAttachment2, label: "Files and folders" },
  { icon: RiFocus3Line, label: "Goal", description: "Set a goal for faster results" },
  { icon: RiListCheck3, label: "Plan mode", description: "Manage complex tasks" },
];

export function Example() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <Dropdown isOpen={isOpen} onOpenChange={setIsOpen}>
      <DropdownTrigger
        aria-label="Add to chat"
        className="flex size-9 items-center justify-center rounded-full bg-background-secondary-default p-2 transition-colors hover:bg-background-secondary-hover"
      >
        <RiAddLine
          className={cx(
            "size-5 text-foreground-icon-secondary transition-transform duration-200",
            isOpen && "rotate-45",
          )}
          aria-hidden
        />
      </DropdownTrigger>

      <DropdownPopover aria-label="Add to chat" className="w-[361px] p-2" dialogClassName="gap-2">
        <DropdownGroup label="Add">
          {ROWS.map(({ icon: Icon, label, description }) => (
            <DropdownItem key={label} onSelect={() => setIsOpen(false)} className="px-2 py-1.5">
              <Icon className="size-5 shrink-0 text-foreground-icon-secondary" aria-hidden />
              <span className="truncate text-body-medium whitespace-nowrap">
                <span className="text-text-primary">{label}</span>
                {description && <span className="ml-1.5 text-text-secondary">{description}</span>}
              </span>
            </DropdownItem>
          ))}
        </DropdownGroup>
      </DropdownPopover>
    </Dropdown>
  );
}
```

### Código-fonte

```tsx
// components/base/dropdown/dropdown.tsx
"use client";

import { createContext, useContext, useRef, useState, type ComponentProps, type ReactNode, type RefObject } from "react";
import {
  Button as AriaButton,
  Dialog as AriaDialog,
  DialogTrigger as AriaDialogTrigger,
  Popover as AriaPopover,
} from "react-aria-components";
import {
  MENU_DIVIDER_COMPACT,
  MENU_ITEM,
  MENU_ITEM_ACTIVE,
  MENU_ITEM_COMPACT,
  MENU_ITEM_INTERACTIVE,
  MENU_POPOVER_COMPACT,
  MENU_POPOVER_SURFACE,
  MENU_POPOVER_WIDTH,
} from "@/components/base/dropdown/menu-styles";
import { cx } from "@/utils/cx";
import { useDismissOnOutsidePress, useTriggerToggle } from "@/utils/use-dismiss-on-outside-press";

/**
 * Dropdown — the BoardUI popover-menu recipe as composable primitives, built
 * on React Aria's DialogTrigger/Popover. Unlike Select (which picks a value
 * into a trigger), Dropdown is a free-form menu surface: grouped rows of
 * actions, headers, footers, whatever the panel needs.
 *
 * The same recipe powers the dashboard sidebar's team/account menus and the
 * AI chat template's add/model/folder menus:
 *
 * - Panel: white, 1px border/button/default, radius 16, p 10, shadow/dropdown.
 * - Appear animation: 150ms fade + scale-95 + 2px blur in and out.
 * - Rows: rounded-2lg, background/secondary/hover on hover and on the selected
 *   row, body-medium labels, 4px apart (the panel's flex column carries a
 *   gap-1, the same rhythm as the Select listbox).
 *
 * Composition:
 *
 * ```tsx
 * <Dropdown isOpen={isOpen} onOpenChange={setIsOpen}>
 *   <DropdownTrigger>Open</DropdownTrigger>
 *   <DropdownPopover aria-label="Actions" placement="bottom start">
 *     <DropdownGroup label="Add">
 *       <DropdownItem onSelect={close}>…row content…</DropdownItem>
 *     </DropdownGroup>
 *     <DropdownDivider />
 *     <DropdownGroup label="Plugins">…</DropdownGroup>
 *   </DropdownPopover>
 * </Dropdown>
 * ```
 *
 * State can be uncontrolled (omit isOpen/onOpenChange) — control it when the
 * trigger needs to react to the open state (e.g. rotating a chevron).
 *
 * `variant="compact"` on the DropdownPopover is BoardUI's compact dropdown,
 * the one Select opens and the sidebar's account menu wears: a 14px panel at
 * 4px padding over px-2 py-1.5 rows. Rows, group labels and dividers inside
 * it tighten to match, so nothing needs a className of its own.
 */

export type DropdownVariant = "comfortable" | "compact";

/** The panel's density, read by the rows, groups and dividers inside it. */
const DropdownVariantContext = createContext<DropdownVariant>("comfortable");

/* ------------------------------------------------------------------- shell */

interface DropdownContextValue {
  triggerRef: RefObject<HTMLButtonElement | null>;
  popoverRef: RefObject<HTMLElement | null>;
}

const DropdownContext = createContext<DropdownContextValue | null>(null);

export interface DropdownProps {
  isOpen?: boolean;
  onOpenChange?: (isOpen: boolean) => void;
  /** Trigger (a DropdownTrigger) followed by a DropdownPopover. */
  children: ReactNode;
}

/**
 * The popover is `isNonModal`: react-aria's modal scroll lock puts
 * `overflow: hidden` on <html>, which collapses the page scroll position and
 * visibly yanks sticky layout (e.g. the docs sidebar) whenever a menu opens.
 * Non-modal skips the lock, but react-aria hard-couples outside-press
 * dismissal to modality — so open state lives here (bridging any controlled
 * props) and dismissal is restored via useDismissOnOutsidePress, the same
 * fix as Select and the date-picker family.
 */
export function Dropdown({ isOpen: controlledOpen, onOpenChange, children }: DropdownProps) {
  const triggerRef = useRef<HTMLButtonElement>(null);
  const popoverRef = useRef<HTMLElement>(null);
  const [uncontrolledOpen, setUncontrolledOpen] = useState(false);

  const isOpen = controlledOpen ?? uncontrolledOpen;
  const setOpen = (next: boolean) => {
    setUncontrolledOpen(next);
    onOpenChange?.(next);
  };

  useDismissOnOutsidePress(isOpen, () => setOpen(false), [triggerRef, popoverRef]);
  // Pressing the trigger while open closes the menu instead of reopening
  const allowOpenChange = useTriggerToggle(isOpen, triggerRef);

  return (
    <DropdownContext.Provider value={{ triggerRef, popoverRef }}>
      <AriaDialogTrigger isOpen={isOpen} onOpenChange={(o) => allowOpenChange(o) && setOpen(o)}>
        {children}
      </AriaDialogTrigger>
    </DropdownContext.Provider>
  );
}

/** The element that opens the menu. Style it entirely via className. */
export function DropdownTrigger({ className, ...props }: ComponentProps<typeof AriaButton>) {
  const context = useContext(DropdownContext);
  return (
    <AriaButton
      ref={context?.triggerRef}
      {...props}
      className={cx(
        "cursor-pointer outline-none focus-visible:ring-2 focus-visible:ring-border-focus-ring",
        className as string,
      )}
    />
  );
}

/* ------------------------------------------------------------------- panel */

export interface DropdownPopoverProps
  extends Pick<ComponentProps<typeof AriaPopover>, "placement" | "offset" | "crossOffset"> {
  "aria-label": string;
  /** Extra classes on the panel — e.g. a width override (default w-[266px]). */
  className?: string;
  /** Classes on the inner dialog (the flex column), e.g. gap between groups. */
  dialogClassName?: string;
  /**
   * `comfortable` (default): the roomy radius/2xl panel at 10px padding.
   * `compact`: the 14px panel at 4px padding, with its rows, group labels
   * and dividers tightened to match.
   */
  variant?: DropdownVariant;
  children: ReactNode;
}

export function DropdownPopover({
  "aria-label": ariaLabel,
  placement = "bottom start",
  offset = 4,
  crossOffset,
  className,
  dialogClassName,
  variant = "comfortable",
  children,
}: DropdownPopoverProps) {
  const context = useContext(DropdownContext);
  return (
    <AriaPopover
      ref={context?.popoverRef}
      isNonModal
      placement={placement}
      offset={offset}
      crossOffset={crossOffset}
      className={cx(
        MENU_POPOVER_WIDTH,
        MENU_POPOVER_SURFACE,
        variant === "compact" && MENU_POPOVER_COMPACT,
        className,
      )}
    >
      {/* gap-1 keeps bare DropdownItems 4px apart, the same rhythm as the
          Select listbox; DropdownDivider's margins are sized to absorb it. */}
      <AriaDialog aria-label={ariaLabel} className={cx("flex flex-col gap-1 outline-none", dialogClassName)}>
        <DropdownVariantContext.Provider value={variant}>{children}</DropdownVariantContext.Provider>
      </AriaDialog>
    </AriaPopover>
  );
}

/* ----------------------------------------------------------------- content */

export interface DropdownGroupProps {
  /** Muted body-medium heading above the rows. */
  label?: string;
  className?: string;
  children: ReactNode;
}

export function DropdownGroup({ label, className, children }: DropdownGroupProps) {
  const compact = useContext(DropdownVariantContext) === "compact";
  return (
    // pt-1 is spacing for the group LABEL — a label-less group must not
    // carry it, or its first row floats 4px lower than the panel padding
    // implies (visible as extra space above the first item's hover pill).
    <div className={cx("flex w-full flex-col", compact ? "gap-1" : "gap-1.5", label && "pt-1", className)}>
      {label && <span className="ps-2 text-body-medium text-text-secondary">{label}</span>}
      <div className="flex w-full flex-col gap-1">{children}</div>
    </div>
  );
}

export interface DropdownItemProps {
  /** Highlights the row like the hover state (current selection). */
  selected?: boolean;
  onSelect?: () => void;
  /** Row padding is p-2, or px-2 py-1.5 in a compact panel. */
  className?: string;
  children: ReactNode;
}

/**
 * A menu row. Content is free-form — icon + label, avatar + name, label +
 * trailing badge — laid out in a gap-2 flex row.
 */
export function DropdownItem({ selected, onSelect, className, children }: DropdownItemProps) {
  const compact = useContext(DropdownVariantContext) === "compact";
  return (
    <button
      type="button"
      aria-pressed={selected}
      onClick={onSelect}
      className={cx(
        MENU_ITEM,
        compact && MENU_ITEM_COMPACT,
        selected ? MENU_ITEM_ACTIVE : MENU_ITEM_INTERACTIVE,
        className,
      )}
    >
      {children}
    </button>
  );
}

/** Full-bleed 1px divider between groups (bleeds through the panel's p-2.5).
 *  my-1.5 + the dialog's gap-1 on both sides = the original 10px breathing room. */
export function DropdownDivider({ className }: { className?: string }) {
  const compact = useContext(DropdownVariantContext) === "compact";
  return <div className={cx("-mx-2.5 my-1.5 h-px shrink-0 bg-border-button-default", compact && MENU_DIVIDER_COMPACT, className)} />;
}
```

---

## 7. Modal

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/modal |
| **Instalação** | `npx boardui@latest add modal` |
| **Registry JSON** | https://www.boardui.com/r/modal.json |

> Concentre uma tarefa em um diálogo sobre a página, com um diálogo de alerta para confirmações destrutivas.

### Uso

```tsx
import { RiMailLine, RiUserAddLine } from "@remixicon/react";
import { Button } from "@/components/base/buttons/button";
import { Input } from "@/components/base/input/input";
import { Modal, ModalBody, ModalFooter, ModalHeader, ModalTrigger } from "@/components/base/modal/modal";
import { Select, SelectItem } from "@/components/base/select/select";

export function Example() {
  return (
    <ModalTrigger>
      <Button leadingIcon={RiUserAddLine}>Invite teammates</Button>
      <Modal>
        {({ close }) => (
          <>
            <ModalHeader
              title="Invite teammates"
              description="They get an email with a link to join the Acme workspace."
            />
            <ModalBody>
              <form id="invite-form" className="flex flex-col gap-4" onSubmit={(event) => { event.preventDefault(); close(); }}>
                <Input label="Email address" type="email" placeholder="name@company.com" leadingIcon={RiMailLine} isRequired />
                <Select label="Role" defaultSelectedKey="member" className="gap-1.5" triggerClassName="w-full" popoverClassName="w-(--trigger-width)">
                  <SelectItem id="admin" textValue="Admin">Admin</SelectItem>
                  <SelectItem id="member" textValue="Member">Member</SelectItem>
                  <SelectItem id="viewer" textValue="Viewer">Viewer</SelectItem>
                </Select>
              </form>
            </ModalBody>
            <ModalFooter>
              <Button variant="secondary" onClick={close}>Cancel</Button>
              <Button type="submit" form="invite-form">Send invite</Button>
            </ModalFooter>
          </>
        )}
      </Modal>
    </ModalTrigger>
  );
}
```

### Código-fonte

```tsx
// components/base/modal/modal.tsx
"use client";

import {
  Children,
  createContext,
  isValidElement,
  useContext,
  useId,
  useLayoutEffect,
  useState,
} from "react";
import type { ComponentType, ReactElement, ReactNode } from "react";
import {
  Dialog as AriaDialog,
  DialogTrigger as AriaDialogTrigger,
  Heading as AriaHeading,
  Modal as AriaModal,
  ModalOverlay as AriaModalOverlay,
  OverlayTriggerStateContext,
  Pressable,
} from "react-aria-components";
import type { DialogRenderProps, DialogTriggerProps, ModalOverlayProps } from "react-aria-components";
import { RiErrorWarningLine } from "@remixicon/react";
import { Button } from "@/components/base/buttons/button";
import { CloseButton } from "@/components/base/buttons/close-button";
import { SpinnerGlyph } from "@/components/base/spinner/spinner";
import { useDirection } from "@/components/foundations/direction/direction";
import { ScrollFade, useScrollFade } from "@/components/foundations/scroll-fade/scroll-fade";
import { cx, sortCx } from "@/utils/cx";

/**
 * Modal — a centred dialog over a dimmed page, built on React Aria's
 * ModalOverlay / Modal / Dialog: focus is trapped inside and returns to the
 * trigger on close, the page behind stops scrolling, and Escape or a press on
 * the backdrop dismisses it.
 *
 *   <ModalTrigger>
 *     <Button>Invite teammates</Button>
 *     <Modal>
 *       {({ close }) => (
 *         <>
 *           <ModalHeader title="Invite teammates" description="…" />
 *           <ModalBody>…</ModalBody>
 *           <ModalFooter>
 *             <Button variant="secondary" onClick={close}>Cancel</Button>
 *             <Button onClick={close}>Send invites</Button>
 *           </ModalFooter>
 *         </>
 *       )}
 *     </Modal>
 *   </ModalTrigger>
 *
 * Or control it from your own state with `isOpen` / `onOpenChange`, no trigger.
 * `AlertDialog` is the destructive-confirm preset: role="alertdialog", no
 * backdrop dismissal, focus starts on Cancel.
 *
 * Surface and motion follow Settings Modal: black/70 backdrop fading over
 * 300ms; the panel fades and sharpens from scale 0.85 and a 4px blur over
 * 300ms on the iOS sheet curve, and plays the same transition in reverse
 * before it unmounts. Reduced motion keeps the fade and drops the scale and
 * blur.
 */

type IconComponent = ComponentType<{ className?: string; "aria-hidden"?: boolean | "true" | "false" }>;

export type ModalSize = "sm" | "md" | "lg" | "xl";

const styles = sortCx({
  overlay: "group/modal fixed inset-x-0 top-0 z-100 flex h-(--visual-viewport-height) items-center justify-center p-4 sm:p-6",
  backdrop: [
    "absolute inset-0 bg-black/70",
    "transition-opacity duration-300 ease-out",
    "group-data-[entering]/modal:opacity-0 group-data-[exiting]/modal:opacity-0",
  ].join(" "),
  modal: [
    "relative flex max-h-full w-full flex-col outline-none",
    "transform-gpu transition-[opacity,scale,filter] duration-300 ease-[cubic-bezier(0.32,0.72,0,1)]",
    "data-[entering]:opacity-0 data-[exiting]:opacity-0",
    "motion-safe:data-[entering]:scale-[0.85] motion-safe:data-[entering]:blur-[4px]",
    "motion-safe:data-[exiting]:scale-[0.85] motion-safe:data-[exiting]:blur-[4px]",
  ].join(" "),
  dialog: [
    // overflow-CLIP, not hidden: a hidden box is still programmatically
    // scrollable, so focusing a field clipped by the body's scroller could
    // scroll the whole panel instead (see Settings Modal).
    // 16px all round (the header, body and footer carry the matching px-4),
    // and 8px between the three: content starts 12px under the title's line.
    "flex min-h-0 flex-col gap-2 overflow-clip py-4 outline-none",
    // Settings Modal's surface: page white in light mode, and in dark mode a
    // ground darker than the inputs and menus it holds, so they keep an edge.
    "rounded-3xl border border-separator-border bg-background-full shadow-xs",
  ].join(" "),
  size: {
    sm: "max-w-[400px]",
    md: "max-w-[480px]",
    lg: "max-w-[640px]",
    xl: "max-w-[800px]",
  },
  icon: {
    default: "bg-background-tertiary-default text-foreground-icon-secondary",
    danger: "bg-notification-error-background text-notification-error-foreground",
  },
});

/* ------------------------------------------------------------------ context */

interface ModalContextValue {
  descriptionId: string;
  setDescribed: (described: boolean) => void;
}

const ModalContext = createContext<ModalContextValue | null>(null);

/** Closes the surrounding Modal, Drawer, or AlertDialog. */
export function useModalClose() {
  const state = useContext(OverlayTriggerStateContext);
  return () => state?.close();
}

/* ------------------------------------------------------------------ trigger */

export interface ModalTriggerProps extends Omit<DialogTriggerProps, "children"> {
  /**
   * The trigger, then the Modal (or AlertDialog). The trigger can be any
   * BoardUI button: anything that forwards its ref and spreads its props.
   * React Aria's own Button already speaks to DialogTrigger; use that
   * directly instead of wrapping it here.
   */
  children: ReactNode;
}

export function ModalTrigger({ children, ...props }: ModalTriggerProps) {
  const [trigger, ...rest] = Children.toArray(children);
  return (
    <AriaDialogTrigger {...props}>
      {isValidElement(trigger) ? <Pressable>{trigger as ReactElement<Record<string, unknown>, string>}</Pressable> : trigger}
      {rest}
    </AriaDialogTrigger>
  );
}

/* -------------------------------------------------------------------- modal */

export interface ModalProps extends Omit<ModalOverlayProps, "children" | "className" | "style"> {
  /** Panel width: 400, 480 (default), 640, or 800px. */
  size?: ModalSize;
  /** `alertdialog` for confirmations that interrupt the user; see AlertDialog. */
  role?: "dialog" | "alertdialog";
  /** Accessible name when the content has no ModalHeader title. */
  "aria-label"?: string;
  /** Classes on the panel surface (the dialog). */
  className?: string;
  /** Classes on the full-screen overlay, e.g. to align the panel to the top. */
  overlayClassName?: string;
  children: ReactNode | ((renderProps: DialogRenderProps) => ReactNode);
}

export function Modal({
  size = "md",
  role,
  "aria-label": ariaLabel,
  className,
  overlayClassName,
  isDismissable = true,
  children,
  ...props
}: ModalProps) {
  const direction = useDirection();

  return (
    <AriaModalOverlay {...props} dir={direction} isDismissable={isDismissable} className={cx(styles.overlay, overlayClassName)}>
      <div aria-hidden className={styles.backdrop} />
      <AriaModal className={cx(styles.modal, styles.size[size])}>
        <ModalDialog role={role} aria-label={ariaLabel} className={className}>
          {children}
        </ModalDialog>
      </AriaModal>
    </AriaModalOverlay>
  );
}

export interface ModalDialogProps {
  role?: "dialog" | "alertdialog";
  "aria-label"?: string;
  /** Classes merged onto the panel surface. */
  className?: string;
  children: ReactNode | ((renderProps: DialogRenderProps) => ReactNode);
}

/**
 * The panel surface and dialog element shared by Modal and Drawer: the
 * ModalHeader title names it and the description is wired to
 * aria-describedby. Render it inside a React Aria Modal.
 */
export function ModalDialog({ role, "aria-label": ariaLabel, className, children }: ModalDialogProps) {
  const descriptionId = useId();
  const [described, setDescribed] = useState(false);

  return (
    <AriaDialog
      role={role}
      aria-label={ariaLabel}
      aria-describedby={described ? descriptionId : undefined}
      className={cx(styles.dialog, className)}
    >
      {(renderProps) => (
        <ModalContext.Provider value={{ descriptionId, setDescribed }}>
          {typeof children === "function" ? children(renderProps) : children}
        </ModalContext.Provider>
      )}
    </AriaDialog>
  );
}

/* ------------------------------------------------------------------ content */

export interface ModalHeaderProps {
  title: ReactNode;
  /** Supporting copy under the title; announced as the dialog's description. */
  description?: ReactNode;
  /** Remix Icon shown in a 40px circle above the title. */
  icon?: IconComponent;
  /** `danger` tints the icon circle for destructive dialogs. */
  tone?: "default" | "danger";
  /** Show the dismiss button in the top corner. Default true. */
  showCloseButton?: boolean;
  closeLabel?: string;
  className?: string;
  /** Extra content under the description, e.g. tabs or a step indicator. */
  children?: ReactNode;
}

export function ModalHeader({
  title,
  description,
  icon: Icon,
  tone = "default",
  showCloseButton = true,
  closeLabel = "Close",
  className,
  children,
}: ModalHeaderProps) {
  const context = useContext(ModalContext);
  const close = useModalClose();
  const setDescribed = context?.setDescribed;
  const hasDescription = description != null && description !== false;

  useLayoutEffect(() => {
    if (!hasDescription || !setDescribed) return;
    setDescribed(true);
    return () => setDescribed(false);
  }, [hasDescription, setDescribed]);

  return (
    <div className={cx("flex shrink-0 items-start gap-3 px-4", className)}>
      <div className="flex min-w-0 flex-1 flex-col">
        {Icon ? (
          <span className={cx("mb-3 flex size-10 shrink-0 items-center justify-center rounded-full", styles.icon[tone])}>
            <Icon className="size-5" aria-hidden />
          </span>
        ) : null}
        {/* A label, not a headline: Body 1/Medium in a 28px row (py-1), so
            what the panel holds leads. The row is also what the 24px close
            button centres on, and its bottom 4px spaces the description. */}
        <AriaHeading slot="title" className="py-1 text-body-medium text-text-primary">
          {title}
        </AriaHeading>
        {hasDescription ? (
          <p id={context?.descriptionId} className="text-body-regular text-text-secondary">
            {description}
          </p>
        ) : null}
        {children}
      </div>
      {showCloseButton ? (
        <CloseButton size="sm" aria-label={closeLabel} onClick={close} className="mt-0.5 -me-1 shrink-0" />
      ) : null}
    </div>
  );
}

export interface ModalBodyProps {
  /** Classes on the scrolling region (it carries px-4 by default). */
  className?: string;
  children: ReactNode;
}

/**
 * The content between the header and the footer. It scrolls on its own when
 * the panel reaches the viewport's height, with the header and footer held
 * in place and a progressive blur softening the top edge once scrolled.
 *
 * With no footer after it, the body is the last thing in the panel, and the
 * panel's 16px bottom padding moves inside the scroller: a long list then
 * scrolls right to the panel's edge instead of being cut off 16px short of
 * it, and still rests 16px clear of the edge at its end.
 */
export function ModalBody({ className, children }: ModalBodyProps) {
  const fade = useScrollFade();
  return (
    // flex-1 fills a full-height panel (Drawer) and is inert in an
    // auto-height one: a 0% basis against an indefinite height acts as auto.
    <div className="group/body relative flex min-h-0 flex-1 flex-col last:-mb-4">
      <div
        onScroll={fade.onScroll}
        className={cx(
          "min-h-0 flex-1 overflow-y-auto overscroll-contain px-4 py-1 text-body-regular text-text-secondary group-last/body:pb-4",
          className,
        )}
      >
        {children}
      </div>
      <ScrollFade progress={fade.progress} surfaceClassName="from-background-full" />
    </div>
  );
}

export function ModalFooter({ className, children }: { className?: string; children: ReactNode }) {
  return (
    <div
      className={cx(
        // Stacked full-width on phones (primary action on top), a trailing
        // row from sm up. 8px extra over the dialog's gap-2 sets the actions
        // 16px from the content, the panel's own inset.
        "mt-2 flex shrink-0 flex-col-reverse gap-2 px-4 sm:flex-row sm:items-center sm:justify-end",
        className,
      )}
    >
      {children}
    </div>
  );
}

/* ------------------------------------------------------------- alert dialog */

export interface AlertDialogProps
  extends Omit<ModalProps, "children" | "role" | "aria-label" | "isDismissable"> {
  title: ReactNode;
  description?: ReactNode;
  /** `danger` (default) pairs a tinted warning icon with a danger confirm button. */
  variant?: "danger" | "default";
  /** Leading icon; `false` hides it. Defaults to a warning glyph. */
  icon?: IconComponent | false;
  confirmLabel?: ReactNode;
  cancelLabel?: ReactNode;
  /**
   * Runs on confirm. Return a promise to keep the dialog open until it
   * settles: Cancel is disabled, and the confirm button turns busy with a
   * spinner and `pendingLabel`. It closes on success and stays open if the
   * promise rejects.
   */
  onConfirm?: () => void | Promise<unknown>;
  onCancel?: () => void;
  /** Confirm-button label while an async `onConfirm` runs. */
  pendingLabel?: ReactNode;
  /** Disables the confirm action, e.g. until a confirmation phrase is typed. */
  isConfirmDisabled?: boolean;
  /** Close on a backdrop press. Off by default: an alert asks for an answer. */
  isDismissable?: boolean;
  /** Extra content between the description and the actions. */
  children?: ReactNode;
}

/** Spinner sized for Button's icon slot, in the button's own text colour. */
function PendingGlyph({ className }: { className?: string }) {
  return <SpinnerGlyph size="sm" className={cx(className, "text-current")} />;
}

export function AlertDialog({
  title,
  description,
  variant = "danger",
  icon = RiErrorWarningLine,
  confirmLabel = "Confirm",
  cancelLabel = "Cancel",
  onConfirm,
  onCancel,
  pendingLabel,
  isConfirmDisabled = false,
  isDismissable = false,
  size = "sm",
  children,
  ...props
}: AlertDialogProps) {
  const [pending, setPending] = useState(false);

  return (
    <Modal {...props} size={size} role="alertdialog" isDismissable={isDismissable && !pending} isKeyboardDismissDisabled={pending}>
      {({ close }) => {
        const confirm = async () => {
          if (pending) return;
          const result = onConfirm?.();
          if (!result || typeof result.then !== "function") return close();
          setPending(true);
          try {
            await result;
            close();
          } catch {
            // Stay open: the caller reports the failure.
          } finally {
            setPending(false);
          }
        };

        return (
          <>
            <ModalHeader
              title={title}
              description={description}
              icon={icon || undefined}
              tone={variant === "danger" ? "danger" : "default"}
              showCloseButton={false}
            />
            {children ? <ModalBody>{children}</ModalBody> : null}
            <ModalFooter>
              <Button
                variant="secondary"
                autoFocus
                disabled={pending}
                onClick={() => {
                  onCancel?.();
                  close();
                }}
              >
                {cancelLabel}
              </Button>
              <Button
                variant={variant === "danger" ? "danger" : "primary"}
                // Busy rather than disabled while pending: the button keeps
                // its colour, so the spinner on it stays legible.
                disabled={isConfirmDisabled}
                aria-busy={pending || undefined}
                leadingIcon={pending ? PendingGlyph : undefined}
                onClick={confirm}
              >
                {pending && pendingLabel ? pendingLabel : confirmLabel}
              </Button>
            </ModalFooter>
          </>
        );
      }}
    </Modal>
  );
}
```

---

## 8. Notificação

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/notification |
| **Instalação** | `npx boardui@latest add notification` |
| **Registry JSON** | https://www.boardui.com/r/notification.json |

> Uma mensagem flutuante flexível para feedback e atividade do produto - seis posições de viewport mais informação, sucesso, erro, icon personalizado, avatar, botão de ação e variantes de auto-despedimento cronometradas em um componente.

### Uso

```tsx
import { Notification } from "@/components/base/notification/notification";

export function Example() {
  return (
    <Notification
      avatar={{
        src: "/avatars/katherine-moss.webp",
        alt: "Katherine Moss",
        presence: "online",
      }}
      title="Katherine Moss"
      timestamp="2 mins ago"
      description="I've finished adding my notes. Happy for us to review whenever you're ready!"
      actions={[
        { label: "Dismiss", variant: "secondary" },
        { label: "View changelog", variant: "primary" },
      ]}
    />
  );
}
```

### Código-fonte

```tsx
// components/base/notification/notification.tsx
"use client";

import { useDirection } from "@/components/foundations/direction/direction";
import type {
  ComponentType,
  HTMLAttributes,
  ReactNode,
  Ref,
} from "react";
import {
  Children,
  isValidElement,
  useEffect,
  useRef,
  useState,
  useSyncExternalStore,
} from "react";
import { createPortal } from "react-dom";
import {
  RiCheckboxCircleFill,
  RiErrorWarningFill,
  RiInformationFill,
  RiNotification3Fill,
} from "@remixicon/react";
import { AnimatePresence, motion } from "motion/react";
import { Avatar, type AvatarProps } from "@/components/base/avatar/avatar";
import { Button, type ButtonProps } from "@/components/base/buttons/button";
import { CloseButton } from "@/components/base/buttons/close-button";
import { cx, sortCx } from "@/utils/cx";

export type NotificationStatus = "neutral" | "information" | "success" | "error";

export type NotificationPosition =
  | "top-start"
  | "top-end"
  | "bottom-start"
  | "bottom-end"
  | "top-left"
  | "top-center"
  | "top-right"
  | "bottom-left"
  | "bottom-center"
  | "bottom-right";

type IconComponent = ComponentType<{
  className?: string;
  "aria-hidden"?: boolean | "true" | "false";
}>;

export type NotificationAvatar = Omit<AvatarProps, "size"> & {
  presence?: "online" | "busy" | "offline";
};

export type NotificationAction = {
  label: ReactNode;
  onClick?: () => void;
  variant?: ButtonProps["variant"];
};

export interface NotificationProps
  extends Omit<
    HTMLAttributes<HTMLDivElement>,
    | "title"
    | "onDrag"
    | "onDragStart"
    | "onDragEnd"
    | "onAnimationStart"
    | "onAnimationEnd"
  > {
  title: ReactNode;
  description?: ReactNode;
  timestamp?: ReactNode;
  status?: NotificationStatus;
  /** Custom leading icon. Defaults to the icon associated with `status`. */
  icon?: IconComponent;
  /** Avatar leading visual. When set, it takes precedence over `icon`. */
  avatar?: NotificationAvatar;
  /** Optional small BoardUI action buttons rendered below the message. */
  actions?: NotificationAction[];
  dismissible?: boolean;
  closeLabel?: string;
  /** Called after the dismiss animation completes. */
  onDismiss?: () => void;
  /**
   * Automatically dismiss after this many milliseconds. A 3px blue countdown
   * bar is rendered along the full bottom edge for the same duration.
   */
  autoDismissDuration?: number;
  /**
   * Hold the auto-dismiss countdown and its bar, e.g. while the pointer or
   * focus is in a toast stack. The countdown resumes where it stopped.
   */
  paused?: boolean;
  /** Dismiss from outside: plays the exit animation, then calls `onDismiss`. */
  dismissed?: boolean;
  /** Optional entrance delay in seconds. */
  introDelay?: number;
  ref?: Ref<HTMLDivElement>;
}

export interface NotificationViewportProps
  extends Omit<
    HTMLAttributes<HTMLDivElement>,
    | "children"
    | "onDrag"
    | "onDragStart"
    | "onDragEnd"
    | "onAnimationStart"
    | "onAnimationEnd"
  > {
  children?: ReactNode;
  /** Edge or corner where the notification stack is anchored. */
  position?: NotificationPosition;
  /** @deprecated Use `position` instead. */
  placement?: Extract<NotificationPosition, "bottom-left" | "bottom-right">;
}

const STATUS_ICON: Record<NotificationStatus, IconComponent> = {
  neutral: RiNotification3Fill,
  information: RiInformationFill,
  success: RiCheckboxCircleFill,
  error: RiErrorWarningFill,
};

const styles = sortCx({
  card: [
    "relative flex w-full items-start gap-3 overflow-hidden p-4 pe-11",
    "rounded-2xl border border-border-button-default",
    "bg-background-primary-default shadow-dropdown",
  ].join(" "),
  visual: "relative flex size-10 shrink-0 items-center justify-center rounded-full",
  icon: "size-5",
  content: "flex min-w-0 flex-1 flex-col gap-1",
  header: "flex min-w-0 flex-wrap items-baseline gap-x-2 gap-y-0.5",
  title: "text-body-medium text-text-primary",
  timestamp: "text-body-regular text-text-tertiary",
  description: "text-body-regular text-text-secondary",
  actions: "mt-1.5 flex flex-wrap items-center gap-2",
  close: "absolute top-3 end-3",
  status: {
    neutral: "bg-background-tertiary-default text-text-secondary",
    information:
      "bg-notification-information-background text-notification-information-foreground",
    success:
      "bg-notification-success-background text-notification-success-foreground",
    error:
      "bg-notification-error-background text-notification-error-foreground",
  },
  presence: {
    online: "bg-lime-500",
    busy: "bg-rose-500",
    offline: "bg-background-quaternary-hover",
  },
});

const VIEWPORT_POSITION = {
  "top-start": "top-3 start-3 items-start sm:top-6 sm:start-6",
  "top-end": "top-3 end-3 items-end sm:top-6 sm:end-6",
  "bottom-start": "bottom-3 start-3 items-start sm:bottom-6 sm:start-6",
  "bottom-end": "end-3 bottom-3 items-end sm:end-6 sm:bottom-6",
  "top-left": "top-3 left-3 items-start sm:top-6 sm:left-6",
  "top-center": "top-3 left-1/2 -translate-x-1/2 items-center sm:top-6",
  "top-right": "top-3 right-3 items-end sm:top-6 sm:right-6",
  "bottom-left": "bottom-3 left-3 items-start sm:bottom-6 sm:left-6",
  "bottom-center":
    "bottom-3 left-1/2 -translate-x-1/2 items-center sm:bottom-6",
  "bottom-right": "right-3 bottom-3 items-end sm:right-6 sm:bottom-6",
} satisfies Record<NotificationPosition, string>;

const subscribeToHydration = () => () => {};

function NotificationAvatarVisual({
  presence,
  className,
  ...avatar
}: NotificationAvatar) {
  return (
    <span className="relative shrink-0">
      <Avatar
        {...avatar}
        size="lg"
        className={cx("size-10", className)}
      />
      {presence ? (
        <span
          aria-hidden
          className={cx(
            "absolute end-0 bottom-0 size-3 rounded-full border-2 border-background-primary-default",
            styles.presence[presence],
          )}
        />
      ) : null}
    </span>
  );
}

export function Notification({
  title,
  description,
  timestamp,
  status = "neutral",
  icon,
  avatar,
  actions,
  dismissible = true,
  closeLabel = "Dismiss notification",
  onDismiss,
  autoDismissDuration,
  paused = false,
  dismissed: dismissedProp = false,
  introDelay,
  className,
  ref,
  role,
  ...props
}: NotificationProps) {
  const [dismissedState, setDismissed] = useState(false);
  const dismissed = dismissedProp || dismissedState;
  const Icon = icon ?? STATUS_ICON[status];
  const hasIntro = introDelay !== undefined;
  const introDelayMs = (introDelay ?? 0) * 1000;
  const timed = Boolean(autoDismissDuration && autoDismissDuration > 0);

  // The countdown bar runs as one native Web Animation so `paused` can hold
  // and resume it in step with the timer below. (Motion's standalone
  // animate() on this child cancelled the card's own enter animation.)
  const barRef = useRef<HTMLSpanElement>(null);
  const bar = useRef<Animation | null>(null);
  const remaining = useRef((autoDismissDuration ?? 0) + introDelayMs);

  useEffect(() => {
    const element = barRef.current;
    if (!timed || !element) return;
    bar.current = element.animate(
      [{ transform: "scaleX(1)" }, { transform: "scaleX(0)" }],
      { duration: autoDismissDuration, delay: introDelayMs, easing: "linear", fill: "forwards" },
    );
    return () => bar.current?.cancel();
  }, [timed, autoDismissDuration, introDelayMs]);

  useEffect(() => {
    if (!timed || dismissed) return;
    if (paused) {
      bar.current?.pause();
      return;
    }
    bar.current?.play();
    const startedAt = performance.now();
    const timer = window.setTimeout(() => setDismissed(true), remaining.current);
    return () => {
      window.clearTimeout(timer);
      remaining.current = Math.max(0, remaining.current - (performance.now() - startedAt));
    };
  }, [timed, paused, dismissed]);

  return (
    <AnimatePresence onExitComplete={onDismiss}>
      {!dismissed ? (
        <motion.div
          ref={ref}
          role={role ?? (status === "error" ? "alert" : "status")}
          initial={
            hasIntro
              ? { opacity: 0, y: 12, scale: 0.97, filter: "blur(4px)" }
              : false
          }
          animate={
            hasIntro
              ? {
                  opacity: 1,
                  y: 0,
                  scale: 1,
                  filter: "blur(0px)",
                  transition: {
                    duration: 0.25,
                    delay: introDelay,
                    ease: "easeOut",
                  },
                }
              : undefined
          }
          exit={{
            opacity: 0,
            y: 8,
            scale: 0.96,
            filter: "blur(3px)",
            transition: { duration: 0.18, ease: "easeOut" },
          }}
          className={cx(styles.card, className)}
          {...props}
        >
          {avatar ? (
            <NotificationAvatarVisual {...avatar} />
          ) : (
            <span className={cx(styles.visual, styles.status[status])}>
              <Icon className={styles.icon} aria-hidden />
            </span>
          )}

          <div className={styles.content}>
            <div className={styles.header}>
              <p className={styles.title}>{title}</p>
              {timestamp ? <span className={styles.timestamp}>{timestamp}</span> : null}
            </div>
            {description ? <p className={styles.description}>{description}</p> : null}

            {actions?.length ? (
              <div className={styles.actions}>
                {actions.map((action, index) => (
                  <Button
                    key={index}
                    size="small"
                    variant={action.variant ?? (index === 0 ? "secondary" : "primary")}
                    onClick={action.onClick}
                  >
                    {action.label}
                  </Button>
                ))}
              </div>
            ) : null}
          </div>

          {dismissible ? (
            <CloseButton
              size="xs"
              aria-label={closeLabel}
              onClick={() => setDismissed(true)}
              className={styles.close}
            />
          ) : null}

          {timed ? (
            <span
              ref={barRef}
              aria-hidden
              className="absolute inset-x-0 bottom-0 h-[3px] origin-left rtl:origin-right bg-accent-600"
            />
          ) : null}
        </motion.div>
      ) : null}
    </AnimatePresence>
  );
}

/**
 * Viewport-level notification region. Anchor the stack to any corner or
 * horizontal center with `position`; children with stable keys move smoothly
 * as notifications enter and leave.
 */
export function NotificationViewport({
  children,
  position,
  placement,
  className,
  "aria-label": ariaLabel = "Notifications",
  ...props
}: NotificationViewportProps) {
  const direction = useDirection();
  const resolvedPosition = position ?? placement ?? "bottom-end";
  const mounted = useSyncExternalStore(
    subscribeToHydration,
    () => true,
    () => false,
  );

  if (!mounted || typeof document === "undefined") return null;

  return createPortal(
    <motion.div
      layoutRoot
      dir={direction}
      aria-label={ariaLabel}
      className={cx(
        "pointer-events-none fixed z-100 flex w-[min(400px,calc(100vw-24px))] flex-col gap-3",
        VIEWPORT_POSITION[resolvedPosition],
        className,
      )}
      {...props}
    >
      <AnimatePresence initial={false} mode="popLayout">
        {Children.toArray(children).map((child, index) => (
          <motion.div
            layout
            key={isValidElement(child) && child.key !== null ? child.key : index}
            className="pointer-events-auto w-full"
            transition={{
              layout: {
                type: "spring",
                stiffness: 520,
                damping: 42,
                mass: 0.7,
              },
            }}
          >
            {child}
          </motion.div>
        ))}
      </AnimatePresence>
    </motion.div>,
    document.body,
  );
}
```

---

## 9. Campo numérico

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/number-field |
| **Instalação** | `npx boardui@latest add number-field` |
| **Registry JSON** | https://www.boardui.com/r/number-field.json |

> Receba assentos, preços e porcentagens como números, formatados para o idioma de quem lê e mantidos dentro dos seus limites.

### Uso

```tsx
import { useState } from "react";
import { NumberField } from "@/components/base/number-field/number-field";

export function Example() {
  const [seats, setSeats] = useState(5);
  const [price, setPrice] = useState(12);
  const [discount, setDiscount] = useState(0.1);
  return (
    <>
      <NumberField label="Seats" value={seats} onChange={setSeats} minValue={1} maxValue={50} hint="Between 1 and 50." />
      <NumberField label="Price per seat" value={price} onChange={setPrice} minValue={0}
        formatOptions={{ style: "currency", currency: "USD" }} />
      <NumberField label="Discount" value={discount} onChange={setDiscount} minValue={0} maxValue={0.5} step={0.05}
        formatOptions={{ style: "percent" }} />
    </>
  );
}
```

### Código-fonte

```tsx
// components/base/number-field/number-field.tsx
"use client";

import type { ComponentType, ReactNode } from "react";
import { Button as AriaButton, NumberField as AriaNumberField } from "react-aria-components";
import type { NumberFieldProps as AriaNumberFieldProps } from "react-aria-components";
import { RiAddLine, RiSubtractLine } from "@remixicon/react";
import { HintText } from "@/components/base/input/hint-text";
import { InputBase } from "@/components/base/input/input";
import type { InputSize } from "@/components/base/input/input";
import { Label } from "@/components/base/input/label";
import { cx } from "@/utils/cx";

/**
 * Number field — a number typed or stepped: seats, a price, a percentage,
 * a weight.
 *
 *   <NumberField label="Seats" defaultValue={5} minValue={1} maxValue={50} />
 *   <NumberField label="Price" defaultValue={49} formatOptions={{ style: "currency", currency: "USD" }} />
 *
 * Input's field (surface, hover and focus rings, invalid and disabled
 * states, two sizes) with minus and plus steppers at its end. Built on React
 * Aria's NumberField, so the value is formatted and parsed for the locale
 * (currency, percent and unit styles through `formatOptions`), stays within
 * `minValue` and `maxValue` on blur, and the steppers switch off at either
 * limit. Up and Down step it, Home and End jump to the limits, the scroll
 * wheel steps it while it has focus (`isWheelDisabled` turns that off), and
 * holding a stepper repeats it.
 */

type IconComponent = ComponentType<{ className?: string; "aria-hidden"?: boolean | "true" | "false" }>;

export interface NumberFieldProps extends Omit<AriaNumberFieldProps, "className" | "children"> {
  label?: ReactNode;
  hint?: ReactNode;
  /** Show an info icon next to the label. */
  tooltip?: boolean | string;
  placeholder?: string;
  /** 36px (default) or 32px. */
  size?: InputSize;
  leadingIcon?: IconComponent;
  /** Hide the minus and plus buttons; the keys still step the value. */
  hideSteppers?: boolean;
  className?: string;
  fieldClassName?: string;
}

const STEPPER = [
  "flex shrink-0 cursor-pointer items-center justify-center rounded-md text-foreground-icon-secondary outline-none",
  "transition-colors duration-150 ease-out hover:bg-background-tertiary-hover hover:text-text-primary",
  "data-[pressed]:bg-background-tertiary-hover data-[focus-visible]:ring-2 data-[focus-visible]:ring-border-focus-ring",
  "data-[disabled]:cursor-not-allowed data-[disabled]:text-input-disabled-text data-[disabled]:hover:bg-transparent",
].join(" ");

export function NumberField({
  label,
  hint,
  tooltip,
  placeholder,
  size = "medium",
  leadingIcon,
  hideSteppers = false,
  "aria-label": ariaLabel,
  className,
  fieldClassName,
  ...props
}: NumberFieldProps) {
  const stepper = cx(STEPPER, size === "small" ? "size-5" : "size-6");

  return (
    <AriaNumberField
      {...props}
      aria-label={ariaLabel ?? (!label ? placeholder : undefined)}
      className={cx("group flex w-full flex-col items-start gap-1", className)}
    >
      {({ isInvalid }) => (
        <>
          {label ? (
            <Label isRequired={props.isRequired} isInvalid={isInvalid} tooltip={tooltip}>
              {label}
            </Label>
          ) : null}
          <InputBase
            size={size}
            placeholder={placeholder}
            leadingIcon={leadingIcon}
            fieldClassName={fieldClassName}
            className="tabular-nums"
            trailingAddon={
              hideSteppers ? undefined : (
                <span className="-my-1 -me-1 flex shrink-0 items-center gap-0.5">
                  <AriaButton slot="decrement" className={stepper}>
                    <RiSubtractLine aria-hidden className="size-4" />
                  </AriaButton>
                  <AriaButton slot="increment" className={stepper}>
                    <RiAddLine aria-hidden className="size-4" />
                  </AriaButton>
                </span>
              )
            }
          />
          {hint ? <HintText isInvalid={isInvalid}>{hint}</HintText> : null}
        </>
      )}
    </AriaNumberField>
  );
}
```

---

## 10. Progresso

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/progress |
| **Instalação** | `npx boardui@latest add progress` |
| **Registry JSON** | https://www.boardui.com/r/progress.json |

> Mostre quanto de uma tarefa já foi feito, ou que ela continua rodando quando ninguém sabe quanto vai demorar.

### Uso

```tsx
import { ProgressBar } from "@/components/base/progress/progress";

export function Example() {
  return (
    <div className="flex w-full max-w-[400px] flex-col gap-6">
      <ProgressBar label="Uploading Q3-report.pdf" value={64} description="12.4 MB, about 20 seconds left" />
      <ProgressBar label="Preparing export" isIndeterminate />
    </div>
  );
}
```

### Código-fonte

```tsx
// components/base/progress/progress.tsx
"use client";

import type { ReactNode } from "react";
import { ProgressBar as AriaProgressBar } from "react-aria-components";
import type { ProgressBarProps as AriaProgressBarProps } from "react-aria-components";
import { Label } from "@/components/base/input/label";
import { SpinnerGlyph } from "@/components/base/spinner/spinner";
import { useDirection } from "@/components/foundations/direction/direction";
import { cx, sortCx } from "@/utils/cx";

/**
 * Progress — how far along a task is: an upload, an import, an onboarding
 * checklist. Built on React Aria's ProgressBar, so it is announced with its
 * label and value, and formats the value for the locale.
 *
 *   <ProgressBar label="Uploading Q3-report.pdf" value={64} />
 *   <ProgressBar label="Preparing export" isIndeterminate />
 *   <ProgressCircle value={64} aria-label="Upload" />
 *
 * The bar is the agent limits card's rounded rail with an accent fill, on
 * File Upload's track colour. The fill moves by translate rather than width, so it eases
 * to each new value on the compositor (500ms, the card's ease-out).
 *
 * Indeterminate, a band of light sweeps the track, drawn like Spinner and
 * Composer Loader: a crisp core with a rounded head, a tight glow and a wide
 * bloom that bleed a few pixels past the rail, the soft layers pulled back
 * so the sharp head leads. It runs right to left in RTL. The ring's
 * indeterminate state is Spinner's orbiting light. Reduced motion slows the
 * sweep rather than stopping it.
 */

export type ProgressSize = "sm" | "md" | "lg";

const EASE = "ease-[cubic-bezier(0.22,1,0.36,1)]";

const styles = sortCx({
  track: {
    sm: "h-1",
    md: "h-1.5",
    lg: "h-2",
  },
  ring: {
    sm: { box: 16, line: 2, spinner: "sm" },
    md: { box: 24, line: 2.5, spinner: "lg" },
    lg: { box: 32, line: 3, spinner: "xl" },
  },
});

/* -------------------------------------------------------------------- bar */

export interface ProgressBarProps extends Omit<AriaProgressBarProps, "children" | "className"> {
  label?: ReactNode;
  /** Show the formatted value at the end of the label row. Default: shown with a label. */
  showValueLabel?: boolean;
  /** Helper text under the bar. */
  description?: ReactNode;
  /** Track thickness: 4, 6 (default), or 8px. */
  size?: ProgressSize;
  className?: string;
}

/** The sweeping band of light for an indeterminate bar. */
function Sweep() {
  return (
    // The clip keeps the light inside the rail's length but lets the glow
    // and bloom bleed past its thickness.
    <span aria-hidden className="absolute inset-0 [clip-path:inset(-8px_0_round_9999px)]">
      <span
        className={cx(
          "absolute inset-y-0 left-0 w-2/5",
          "animate-[bui-progress-sweep_1.6s_cubic-bezier(0.65,0,0.35,1)_infinite]",
          "rtl:[animation-direction:reverse] motion-reduce:[animation-duration:4s]",
        )}
      >
        <span className="absolute inset-0 rtl:-scale-x-100">
          <span className="absolute -inset-y-[5px] right-[10px] left-0 rounded-full bg-linear-to-r from-transparent to-current opacity-30 blur-[5px]" />
          <span className="absolute -inset-y-[1.5px] right-[4px] left-[25%] rounded-full bg-linear-to-r from-transparent to-current opacity-60 blur-[2px]" />
          <span className="absolute inset-y-0 right-0 left-[35%] rounded-full bg-linear-to-r from-transparent to-current" />
        </span>
      </span>
    </span>
  );
}

export interface ProgressTrackProps {
  /** 0 to 100. */
  percentage: number;
  size?: ProgressSize;
  /** Draw the indeterminate sweep instead of a fill. */
  isIndeterminate?: boolean;
  /** Colour of the fill, from the text colour. Default accent. */
  className?: string;
}

/** The rail and its fill, shared by ProgressBar and Meter. */
export function ProgressTrack({ percentage, size = "md", isIndeterminate = false, className }: ProgressTrackProps) {
  const direction = useDirection();
  return (
    // The rail is File Upload's ring track colour, which keeps an edge on
    // every surface in both themes (chart-track matches dark cards).
    <div className={cx("relative w-full rounded-full bg-border-button-default text-accent-500", styles.track[size], className)}>
      {isIndeterminate ? (
        <Sweep />
      ) : (
        <span className="absolute inset-0 overflow-hidden rounded-full">
          <span
            className={cx("absolute inset-0 rounded-full bg-current transition-[translate] duration-500 motion-reduce:transition-none", EASE)}
            style={{ translate: `${(direction === "rtl" ? 1 : -1) * (100 - Math.min(100, Math.max(0, percentage)))}% 0` }}
          />
        </span>
      )}
    </div>
  );
}

export function ProgressBar({
  label,
  showValueLabel,
  description,
  size = "md",
  isIndeterminate,
  className,
  ...props
}: ProgressBarProps) {
  const showValue = showValueLabel ?? (label != null && !isIndeterminate);

  return (
    <AriaProgressBar {...props} isIndeterminate={isIndeterminate} className={cx("flex w-full flex-col gap-1.5", className)}>
      {({ percentage = 0, valueText }) => (
        <>
          {label != null || showValue ? (
            <div className="flex items-baseline justify-between gap-3">
              {label != null ? <Label className="min-w-0 truncate">{label}</Label> : <span />}
              {showValue ? (
                <span className="shrink-0 text-body-medium text-text-secondary tabular-nums">{valueText}</span>
              ) : null}
            </div>
          ) : null}
          <ProgressTrack percentage={percentage} size={size} isIndeterminate={isIndeterminate} />
          {description ? <span className="text-caption-1-medium text-text-secondary">{description}</span> : null}
        </>
      )}
    </AriaProgressBar>
  );
}

/* ------------------------------------------------------------------- ring */

export interface ProgressCircleProps extends Omit<AriaProgressBarProps, "children" | "className"> {
  /** 16, 24 (default), or 32px. */
  size?: ProgressSize;
  /** Colour of the arc, from the text colour. Default accent. */
  className?: string;
}

/**
 * A ring for tight spots: a file tile, a table cell, a checklist header. Name
 * it with `aria-label`. The arc draws by stroke-dashoffset, a paint-only
 * change on a few pixels of SVG, eased like the bar.
 */
export function ProgressCircle({ size = "md", isIndeterminate, className, ...props }: ProgressCircleProps) {
  const { box, line, spinner } = styles.ring[size];
  const radius = (box - line) / 2;
  const circumference = 2 * Math.PI * radius;

  return (
    <AriaProgressBar {...props} isIndeterminate={isIndeterminate} className="inline-flex shrink-0">
      {({ percentage = 0 }) =>
        isIndeterminate ? (
          <SpinnerGlyph size={spinner as "sm" | "lg" | "xl"} className={className} />
        ) : (
          <svg
            aria-hidden
            width={box}
            height={box}
            viewBox={`0 0 ${box} ${box}`}
            className={cx("-rotate-90 text-accent-500", className)}
          >
            <circle cx={box / 2} cy={box / 2} r={radius} fill="none" strokeWidth={line} className="stroke-border-button-default" />
            <circle
              cx={box / 2}
              cy={box / 2}
              r={radius}
              fill="none"
              stroke="currentColor"
              strokeWidth={line}
              strokeLinecap="round"
              strokeDasharray={circumference}
              strokeDashoffset={circumference * (1 - percentage / 100)}
              className={cx("transition-[stroke-dashoffset] duration-500 motion-reduce:transition-none", EASE)}
            />
          </svg>
        )
      }
    </AriaProgressBar>
  );
}
```

---

## 11. Campo de busca

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/search-field |
| **Instalação** | `npx boardui@latest add search-field` |
| **Registry JSON** | https://www.boardui.com/r/search-field.json |

> Deixe as pessoas filtrarem uma lista, uma tabela ou uma central de ajuda enquanto digitam, e limparem tudo com uma tecla.

### Uso

```tsx
import { useState } from "react";
import { SearchField } from "@/components/base/search-field/search-field";

export function Example() {
  const [query, setQuery] = useState("");
  const results = people.filter((person) => person.name.toLowerCase().includes(query.toLowerCase()));
  return (
    <>
      <SearchField aria-label="Search teammates" placeholder="Search teammates" value={query} onChange={setQuery} />
      <TeamList people={results} />
    </>
  );
}
```

### Código-fonte

```tsx
// components/base/search-field/search-field.tsx
"use client";

import { useRef, useState } from "react";
import type { ComponentType, ReactNode } from "react";
import { SearchField as AriaSearchField } from "react-aria-components";
import type { SearchFieldProps as AriaSearchFieldProps } from "react-aria-components";
import { RiSearchLine } from "@remixicon/react";
import { CloseButton } from "@/components/base/buttons/close-button";
import { HintText } from "@/components/base/input/hint-text";
import { InputBase } from "@/components/base/input/input";
import type { InputSize } from "@/components/base/input/input";
import { Label } from "@/components/base/input/label";
import { SpinnerGlyph } from "@/components/base/spinner/spinner";
import { useTemplateCopy } from "@/components/foundations/template-copy/template-copy";
import { cx } from "@/utils/cx";

/**
 * Search field — a text field for a query: filter a list, search a table,
 * look something up.
 *
 *   <SearchField aria-label="Search teammates" placeholder="Search" value={query} onChange={setQuery} />
 *
 * Input's field (surface, hover and focus rings, invalid and disabled states,
 * two sizes) with a search icon and a small clear button that fades in once
 * there is text. It is a pill by default, like the tables' and the docs
 * sidebar's search; `shape="rounded"` matches Input in a form. `isLoading`
 * turns the icon into Spinner's orbiting light while results load.
 *
 * Built on React Aria's SearchField: Escape clears the text, Enter calls
 * `onSubmit`, and the clear button stays out of the tab order, since Escape
 * does its job from the keyboard.
 */

type IconComponent = ComponentType<{ className?: string; "aria-hidden"?: boolean | "true" | "false" }>;

export interface SearchFieldProps extends Omit<AriaSearchFieldProps, "className" | "children"> {
  label?: ReactNode;
  hint?: ReactNode;
  placeholder?: string;
  /** 36px (default) or 32px. */
  size?: InputSize;
  /** `pill` (default) or `rounded`, Input's corners. */
  shape?: "pill" | "rounded";
  /** Show Spinner's light in place of the icon while results load. */
  isLoading?: boolean;
  /** Replaces the search icon. */
  icon?: IconComponent;
  /** Accessible name of the clear button. Default "Clear search". */
  clearLabel?: string;
  className?: string;
  fieldClassName?: string;
}

export function SearchField({
  label,
  hint,
  placeholder,
  size = "medium",
  shape = "pill",
  isLoading = false,
  icon: Icon = RiSearchLine,
  clearLabel = "Clear search",
  value: controlledValue,
  defaultValue = "",
  onChange,
  onClear,
  "aria-label": ariaLabel,
  className,
  fieldClassName,
  ...props
}: SearchFieldProps) {
  const localize = useTemplateCopy();
  const inputRef = useRef<HTMLInputElement>(null);
  const [uncontrolledValue, setUncontrolledValue] = useState(defaultValue);
  const value = controlledValue ?? uncontrolledValue;

  const change = (next: string) => {
    setUncontrolledValue(next);
    onChange?.(next);
  };

  const clear = () => {
    change("");
    onClear?.();
    inputRef.current?.focus();
  };

  return (
    <AriaSearchField
      {...props}
      value={value}
      onChange={change}
      onClear={onClear}
      aria-label={ariaLabel ?? (!label ? placeholder : undefined)}
      className={cx("group flex w-full flex-col items-start gap-1", className)}
    >
      {({ isEmpty, isDisabled, isInvalid }) => (
        <>
          {label ? (
            <Label isRequired={props.isRequired} isInvalid={isInvalid}>
              {label}
            </Label>
          ) : null}
          <InputBase
            ref={inputRef}
            size={size}
            placeholder={placeholder}
            fieldClassName={cx(shape === "pill" && "rounded-full", fieldClassName)}
            className="[&::-webkit-search-cancel-button]:hidden"
            leadingAddon={
              // The icon and the light share one 20px box and cross-fade.
              <span aria-hidden className="relative ms-1 size-5 shrink-0">
                <Icon
                  className={cx(
                    "absolute inset-0 size-5 transition-[opacity,scale] duration-200 ease-out",
                    isLoading && "scale-75 opacity-0",
                  )}
                />
                <span
                  className={cx(
                    "absolute inset-0 flex items-center justify-center transition-[opacity,scale] duration-200 ease-out",
                    // Hidden, the light stays mounted for the fade but stops turning.
                    !isLoading && "scale-75 opacity-0 [&_*]:[animation-play-state:paused]",
                  )}
                >
                  <SpinnerGlyph size="sm" />
                </span>
              </span>
            }
            trailingAddon={
              <CloseButton
                size="2xs"
                aria-label={localize(clearLabel)}
                aria-hidden={isEmpty || undefined}
                tabIndex={-1}
                disabled={isDisabled}
                // Keep focus in the input while the pointer clears it.
                onMouseDown={(event) => event.preventDefault()}
                onClick={clear}
                className={cx(
                  "me-0.5 bg-background-tertiary-hover transition-[opacity,scale,color] duration-150 ease-out",
                  isEmpty || isDisabled ? "pointer-events-none scale-50 opacity-0" : "scale-100 opacity-100",
                )}
              />
            }
          />
          {hint ? <HintText isInvalid={isInvalid}>{hint}</HintText> : null}
        </>
      )}
    </AriaSearchField>
  );
}
```

---

## 12. Tabela

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/table |
| **Instalação** | `npx boardui@latest add table` |
| **Registry JSON** | https://www.boardui.com/r/table.json |

> Uma tabela acessível primitiva construída sobre React Aria - marcação semântica, navegação de teclado, seleção de linhas e colunas classificáveis. Emparelhe-a com a tabela TanStack para ordenação, filtragem e lógica de paginação, como no exemplo abaixo.

### Uso

```tsx
import {
  Table,
  TableHeader,
  TableColumn,
  TableBody,
  TableRow,
  TableCell,
} from "@/components/base/table/table";

export function Example() {
  return (
    <Table aria-label="Users">
      <TableHeader>
        <TableColumn id="name" isRowHeader>Name</TableColumn>
        <TableColumn id="role">Role</TableColumn>
        <TableColumn id="status">Status</TableColumn>
      </TableHeader>
      <TableBody>
        <TableRow id="1">
          <TableCell id="name">Olivia Rhye</TableCell>
          <TableCell id="role">Product Designer</TableCell>
          <TableCell id="status">Active</TableCell>
        </TableRow>
      </TableBody>
    </Table>
  );
}
```

### Código-fonte

```tsx
// components/base/table/table.tsx
"use client";

import {
  Table as AriaTable,
  TableHeader as AriaTableHeader,
  Column as AriaColumn,
  TableBody as AriaTableBody,
  Row as AriaRow,
  Cell as AriaCell,
} from "react-aria-components";
import { cx } from "@/utils/cx";

// Built on React Aria for semantic markup, keyboard navigation, row
// selection and sortable columns. Pair with @tanstack/react-table for
// sorting / filtering / pagination logic (see the example above).

export function Table({ className, ...props }) {
  return (
    <div className="w-full overflow-x-auto">
      <AriaTable className={cx("w-full border-collapse text-left", className)} {...props} />
    </div>
  );
}

// Styling is applied via scoped CSS on '.bui-table' (see styles/globals.css):
//   thead        background/secondary/default, separator borders
//   th           px-3 py-2.5 text-body-medium text-text-tertiary
//   td           px-3 py-2.5 text-body-medium text/primary
//   tbody tr     border-b separator/border (between rows, not after the last)
// so the collection components can be re-exported without wrappers.

export function TableColumn({ className, ...props }) {
  return <AriaColumn className={cx(className)} {...props} />;
}

export function TableRow({ className, ...props }) {
  return <AriaRow className={cx(className)} {...props} />;
}

export function TableCell({ className, ...props }) {
  return <AriaCell className={cx(className)} {...props} />;
}

export { AriaTableHeader as TableHeader, AriaTableBody as TableBody };
```

---

## 13. Toast

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/toast |
| **Instalação** | `npx boardui@latest add toast` |
| **Registry JSON** | https://www.boardui.com/r/toast.json |

> Confirme o que acabou de acontecer com uma notificação curta de qualquer lugar do app, e depois saia do caminho.

### Uso

```tsx
// Once, near the root of the app (layout.tsx)
import { Toaster } from "@/components/base/toast/toast";

<Toaster />

// Anywhere else
import { toast } from "@/components/base/toast/toast";

toast.success("Changes saved", { description: "Your workspace settings are up to date." });

toast.info("Project archived", {
  description: "Acme Dashboard moved to the archive.",
  actions: [{ label: "Undo", onClick: () => restoreProject() }],
});

toast.error("Upload failed", { description: "Q3-report.pdf is larger than 20MB." });
```

### Código-fonte

```tsx
// components/base/toast/toast.tsx
"use client";

import { useEffect, useId, useState, useSyncExternalStore } from "react";
import type { ComponentType, ReactNode } from "react";
import {
  Notification,
  NotificationViewport,
  type NotificationAction,
  type NotificationAvatar,
  type NotificationPosition,
  type NotificationStatus,
} from "@/components/base/notification/notification";
import { cx } from "@/utils/cx";

/**
 * Toast — fire-and-forget notifications from anywhere in the app:
 *
 *   toast.success("Changes saved");
 *   toast.error("Upload failed", { description: "The file is over 20MB." });
 *   const id = toast("Exporting…", { duration: Infinity });
 *   toast.update(id, { title: "Export ready", status: "success", duration: 4000 });
 *   toast.dismiss(id);
 *
 * Render one <Toaster /> near the root of the app. It draws each toast as a
 * Notification card inside a NotificationViewport, so toasts share the
 * card, status icons, countdown bar, enter and exit motion, and the spring
 * that closes the stack's gaps. Extra Toasters render nothing, so a second
 * one in a nested layout never doubles every toast.
 *
 * The region is a polite live region (errors are announced as alerts). Every
 * countdown pauses while the pointer or keyboard focus is inside the stack,
 * so nobody loses a toast while reading it or reaching for its action.
 */

type IconComponent = ComponentType<{ className?: string; "aria-hidden"?: boolean | "true" | "false" }>;

export type ToastId = string | number;

export interface ToastOptions {
  /** Reuse an id to replace a toast that is still showing. */
  id?: ToastId;
  description?: ReactNode;
  status?: NotificationStatus;
  /** Custom leading icon; defaults to the status icon. */
  icon?: IconComponent;
  avatar?: NotificationAvatar;
  /** Small buttons under the message. Pressing one also dismisses the toast. */
  actions?: NotificationAction[];
  /** Milliseconds before it dismisses itself; `Infinity` keeps it until closed. Default from the Toaster (5000). */
  duration?: number;
  /** Show the close button. Default true. */
  dismissible?: boolean;
  /** Called once the toast has left the screen. */
  onDismiss?: () => void;
}

interface ToastRecord extends ToastOptions {
  id: ToastId;
  title: ReactNode;
  dismissed: boolean;
}

/* -------------------------------------------------------------------- store */

let toasts: ToastRecord[] = [];
let nextId = 1;
const listeners = new Set<() => void>();

function emit() {
  for (const listener of listeners) listener();
}

function subscribe(listener: () => void) {
  listeners.add(listener);
  return () => {
    listeners.delete(listener);
  };
}

function show(title: ReactNode, options: ToastOptions = {}): ToastId {
  const id = options.id ?? nextId++;
  const record: ToastRecord = { ...options, id, title, dismissed: false };
  const existing = toasts.findIndex((item) => item.id === id);
  toasts = existing >= 0 ? toasts.map((item, index) => (index === existing ? record : item)) : [...toasts, record];
  emit();
  return id;
}

function remove(id: ToastId) {
  const record = toasts.find((item) => item.id === id);
  toasts = toasts.filter((item) => item.id !== id);
  emit();
  record?.onDismiss?.();
}

/** Show a toast. Returns its id, for `toast.update` and `toast.dismiss`. */
export function toast(title: ReactNode, options?: ToastOptions): ToastId {
  return show(title, options);
}

toast.success = (title: ReactNode, options?: Omit<ToastOptions, "status">) => show(title, { ...options, status: "success" });
toast.error = (title: ReactNode, options?: Omit<ToastOptions, "status">) => show(title, { ...options, status: "error" });
toast.info = (title: ReactNode, options?: Omit<ToastOptions, "status">) => show(title, { ...options, status: "information" });

/** Change a toast that is showing. A new `duration` restarts its countdown. */
toast.update = (id: ToastId, options: ToastOptions & { title?: ReactNode }) => {
  const current = toasts.find((item) => item.id === id && !item.dismissed);
  if (!current) return;
  const { title = current.title, ...rest } = options;
  show(title, { ...current, ...rest, id });
};

/** Dismiss one toast, or every toast when called without an id. */
toast.dismiss = (id?: ToastId) => {
  toasts = toasts.map((item) => (id === undefined || item.id === id ? { ...item, dismissed: true } : item));
  emit();
};

/* ------------------------------------------------------------------ toaster */

// Only the first mounted Toaster draws the stack; the rest stand by and take
// over if it unmounts.
let owners: string[] = [];
const ownerListeners = new Set<() => void>();

function subscribeOwners(listener: () => void) {
  ownerListeners.add(listener);
  return () => {
    ownerListeners.delete(listener);
  };
}

export interface ToasterProps {
  /** Edge or corner the stack is anchored to. Default `bottom-end`. */
  position?: NotificationPosition;
  /** How many toasts show at once; older ones leave as new ones arrive. Default 3. */
  limit?: number;
  /** Default countdown in milliseconds. Default 5000. */
  duration?: number;
  /** Accessible name of the region. */
  "aria-label"?: string;
  /** Accessible name of each toast's close button. */
  closeLabel?: string;
  className?: string;
}

export function Toaster({
  position = "bottom-end",
  limit = 3,
  duration = 5000,
  "aria-label": ariaLabel = "Notifications",
  closeLabel,
  className,
}: ToasterProps) {
  const ownerId = useId();
  const items = useSyncExternalStore(subscribe, () => toasts, () => toasts);
  const isOwner = useSyncExternalStore(subscribeOwners, () => owners[0] === ownerId, () => false);
  const [hovered, setHovered] = useState(false);
  const [focused, setFocused] = useState(false);

  useEffect(() => {
    owners = [...owners, ownerId];
    ownerListeners.forEach((listener) => listener());
    return () => {
      owners = owners.filter((owner) => owner !== ownerId);
      ownerListeners.forEach((listener) => listener());
    };
  }, [ownerId]);

  // Past the limit, the oldest toasts play their exit and make room.
  useEffect(() => {
    if (!isOwner) return;
    const active = items.filter((item) => !item.dismissed);
    if (active.length > limit) {
      const overflow = new Set(active.slice(0, active.length - limit).map((item) => item.id));
      toasts = toasts.map((item) => (overflow.has(item.id) ? { ...item, dismissed: true } : item));
      emit();
    }
  }, [items, limit, isOwner]);

  // A toast removed from under the pointer or focus fires no leave or blur,
  // so an emptied stack resets both, or the next toast would start paused.
  const empty = items.length === 0;
  const [wasEmpty, setWasEmpty] = useState(empty);
  if (empty !== wasEmpty) {
    setWasEmpty(empty);
    if (empty) {
      setHovered(false);
      setFocused(false);
    }
  }

  if (!isOwner) return null;

  return (
    <NotificationViewport
      position={position}
      aria-label={ariaLabel}
      role="region"
      aria-live="polite"
      aria-relevant="additions text"
      className={cx("z-130", className)}
      onPointerEnter={() => setHovered(true)}
      onPointerLeave={() => setHovered(false)}
      onFocus={() => setFocused(true)}
      onBlur={(event) => {
        if (!event.currentTarget.contains(event.relatedTarget as Node | null)) setFocused(false);
      }}
    >
      {items.map((item) => {
        const timeout = item.duration ?? duration;
        return (
          <Notification
            // A toast replaced under the same id remounts, so its countdown restarts.
            key={`${item.id}:${timeout}`}
            title={item.title}
            description={item.description}
            status={item.status}
            icon={item.icon}
            avatar={item.avatar}
            dismissible={item.dismissible ?? true}
            closeLabel={closeLabel}
            actions={item.actions?.map((action) => ({
              ...action,
              onClick: () => {
                action.onClick?.();
                toast.dismiss(item.id);
              },
            }))}
            autoDismissDuration={Number.isFinite(timeout) && timeout > 0 ? timeout : undefined}
            paused={hovered || focused}
            dismissed={item.dismissed}
            introDelay={0}
            onDismiss={() => remove(item.id)}
          />
        );
      })}
    </NotificationViewport>
  );
}
```

---

## 14. Dica (Tooltip)

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/tooltip |
| **Instalação** | `npx boardui@latest add tooltip` |
| **Registry JSON** | https://www.boardui.com/r/tooltip.json |

> Uma dica de superfície de luz construída sobre React Aria - ela abre no hover e foco, gira para ficar na tela, aponta um cuidado em seu gatilho, e borra + escalas de 0,9 no caminho para dentro e para fora. Hover qualquer um dos botões abaixo.

### Uso

```tsx
import { Focusable } from "react-aria-components";
import { Button } from "@/components/base/buttons/button";
import { Tooltip, TooltipTrigger } from "@/components/base/tooltip/tooltip";

export function Example() {
  return (
    <TooltipTrigger delay={0}>
      {/* Focusable adapts our plain-<button> Button into a valid trigger */}
      <Focusable>
        <Button variant="secondary">Hover me</Button>
      </Focusable>
      <Tooltip>12 contributions on April 26</Tooltip>
    </TooltipTrigger>
  );
}
```

### Código-fonte

```tsx
// components/base/tooltip/tooltip.tsx
"use client";

import {
  OverlayArrow as AriaOverlayArrow,
  Tooltip as AriaTooltip,
  TooltipTrigger as AriaTooltipTrigger,
} from "react-aria-components";
import { cx, sortCx } from "@/utils/cx";

// Light-surface tooltip, styled to match the card / dropdown family:
//   surface  bg background/primary/default (white), 1px border/button/default,
//            radius/lg, shadow/dropdown, text/primary.
//   sizes    sm → px 10 py 6, Caption 1/Medium (12px)
//            md → px 12 py 8, Body 1/Medium   (14px)
//   arrow    filled caret that rotates to face the trigger via the
//            OverlayArrow's data-placement.
//
// Behaviour comes from react-aria's TooltipTrigger / Tooltip: hover + focus
// open, Escape closes, collision flipping and the aria-describedby wiring.
// BoardUI opens and begins closing immediately. Its non-interactive surface
// cannot keep itself open after the pointer leaves the trigger.
// The open/close animation blurs + scales from 0.9, in and out.

const sizes = sortCx({
  sm: "px-2.5 py-1.5 text-caption-1-medium",
  md: "px-3 py-2 text-body-medium",
});

export function Tooltip({ children, className, size = "sm", showArrow = true, offset = 10, ...props }) {
  return (
    <AriaTooltip
      offset={offset}
      {...props}
      className={(state) =>
        cx(
          "pointer-events-none z-50 max-w-[240px] select-none rounded-lg border border-border-button-default bg-background-primary-default text-text-primary shadow-dropdown",
          sizes[size],
          "transition duration-200 ease-out",
          "data-[entering]:scale-90 data-[entering]:opacity-0 data-[entering]:blur-[4px]",
          "data-[exiting]:scale-90 data-[exiting]:opacity-0 data-[exiting]:blur-[4px]",
          typeof className === "function" ? className(state) : className,
        )
      }
    >
      {showArrow && (
        <AriaOverlayArrow className="group">
          <svg
            width={12}
            height={6}
            viewBox="0 0 12 6"
            className={cx(
              "block fill-background-primary-default",
              "group-data-[placement=bottom]:rotate-180",
              "group-data-[placement=left]:-rotate-90",
              "group-data-[placement=right]:rotate-90",
            )}
          >
            <path d="M0 0 L6 6 L12 0 Z" />
          </svg>
        </AriaOverlayArrow>
      )}
      {children}
    </AriaTooltip>
  );
}

export function TooltipTrigger({ delay = 0, closeDelay = 0, ...props }) {
  return <AriaTooltipTrigger delay={delay} closeDelay={closeDelay} {...props} />;
}
```

---

## 15. Card de autenticação

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/auth-card |
| **Instalação** | `npx boardui@latest add auth-card` |
| **Registry JSON** | https://www.boardui.com/r/auth-card.json |

> Os fornecedores sentam- se sob o formulário de e-mail e organizam três formas a partir do mesmo array: empilhadas com rótulos, em linha como ícones compactos ou espalhadas por colunas iguais. Passe a mídia para a divisão de duas colunas com arte. Um modo de verificação cobre o passo de código único. O formulário está descontrolado e entrega- lhe o seu FormData, de modo que envolve qualquer biblioteca de autenticação que já use.

### Uso

```tsx
import { AuthCard } from "@/components/application/auth/auth-card";

export function Example() {
  return (
    <AuthCard
      mode="signin"
      layout="stacked"
      providers={["google", "apple", "github"]}
      onSubmit={(data) => signIn("credentials", Object.fromEntries(data))}
      onProvider={(provider) => signIn(provider)}
    />
  );
}
```

### Código-fonte

```tsx
// components/application/auth/auth-card.tsx
"use client";

import type { FormEvent, ReactNode } from "react";
import { useState } from "react";
import { RiMailCheckLine } from "@remixicon/react";
import { Button } from "@/components/base/buttons/button";
import { Checkbox } from "@/components/base/checkbox/checkbox";
import { Divider } from "@/components/base/divider/divider";
import { Input } from "@/components/base/input/input";
import { InputOtp } from "@/components/base/input-otp/input-otp";
import { LinkButton } from "@/components/base/buttons/link-button";
import { SocialButton } from "@/components/base/social-button/social-button";
import { SOCIAL_PROVIDERS, type SocialProvider } from "@/components/base/social-button/social-providers";
import { useTemplateCopy } from "@/components/foundations/template-copy/template-copy";
import { cx } from "@/utils/cx";

// Re-exported so `media` has a batteries-included option and the registry
// installs it alongside the card. Nothing here imports it otherwise.
export {
  AuthMediaCarousel,
  type AuthMediaSlide,
} from "@/components/application/auth/auth-media-carousel";

/**
 * Sign-in and sign-up cards built on the social buttons.
 *
 * The providers render one of three ways, because each is right somewhere:
 *
 *   layout="stacked"  full-width buttons with labels, one per row. Names each
 *                     provider, so it suits a dedicated sign-in page with the
 *                     room to spell them out.
 *   layout="inline"   icon-only squares side by side. Compact enough for a
 *                     modal or a narrow panel, and carries more providers in
 *                     the same space.
 *   layout="grid"     icon-only across equal columns, so a small set reads as
 *                     one row of controls rather than loose squares.
 *
 * All three sit below the email form, never above it, and all three take the
 * same `providers` array, so switching is one prop and the set never has to
 * be written twice.
 *
 * `media` turns the whole thing into a two-column split with artwork beside
 * the form — pass `AuthMediaCarousel` for a set of images that cycles on its
 * own — and `logo` puts a mark above the title.
 *
 * `mode="verify"` is the step after either one: OTP boxes instead of email
 * and password, a resend action instead of a link to the other mode, and no
 * providers at all, since the visitor has already chosen how they sign in.
 *
 * The form is deliberately uncontrolled and `onSubmit`-based: an auth card is
 * the shell around whatever the host app's auth library does, not an opinion
 * about it. Pass `onSubmit` and `onProvider`, or swap the CTA for your own.
 */

export type AuthLayout = "stacked" | "inline" | "grid";
export type AuthMode = "signin" | "signup" | "verify";

export interface AuthCardProps {
  /**
   * `signin` (default), `signup`, or `verify` for the one-time-code step.
   * `verify` swaps the email fields for OTP boxes and drops the providers:
   * the visitor has already chosen how they are signing in.
   */
  mode?: AuthMode;
  /** `verify` only: the address the code went to, shown in the description. */
  email?: string;
  /** `verify` only: how many digits. Defaults to 6. */
  codeLength?: number;
  /** `verify` only: fires once the last box is filled. */
  onComplete?: (code: string) => void;
  /** `verify` only: the resend action. */
  onResend?: () => void;
  /** How the provider buttons are arranged. Defaults to `stacked`. */
  layout?: AuthLayout;
  providers?: SocialProvider[];
  title?: ReactNode;
  description?: ReactNode;
  /**
   * Artwork for the right half. Passing it turns the card into the split
   * layout: form on the left, media on the right, which drops to the form
   * alone below `md` rather than stacking a tall image above the fields.
   */
  media?: ReactNode;
  /**
   * Mark above the title — a wordmark, an app icon, anything. Deliberately a
   * node rather than a src, so the card stays brand-agnostic and an installed
   * copy pulls none of BoardUI's own artwork with it.
   */
  logo?: ReactNode;
  /** Centre the heading, as the split layout usually wants. */
  centered?: boolean;
  /** Sign-up only: adds a stacked confirm-password field. */
  confirmPassword?: boolean;
  /** Small print under the card, outside its border. */
  footnote?: ReactNode;
  /** Fires with the form's own FormData; wire it to your auth library. */
  onSubmit?: (data: FormData) => void;
  onProvider?: (provider: SocialProvider) => void;
  /** Footer link target, e.g. to the opposite mode. */
  switchHref?: string;
  /**
   * Heading level for the card title. Defaults to `1`, because on a real
   * sign-in screen the card *is* the page. Drop it to `2`+ wherever the card
   * is embedded as a preview inside a page that already has an `<h1>` — two
   * `<h1>`s in one document flattens the outline for screen readers and for
   * anything reading the page as a document.
   */
  headingLevel?: 1 | 2 | 3 | 4 | 5 | 6;
  className?: string;
}

const COPY = {
  signin: {
    title: "Welcome back",
    description: "Sign in to pick up where you left off.",
    cta: "Sign in",
    switchLead: "New here?",
    switchAction: "Create an account",
  },
  signup: {
    title: "Create your account",
    description: "Start building with BoardUI in a couple of minutes.",
    cta: "Create account",
    switchLead: "Already have an account?",
    switchAction: "Sign in",
  },
  verify: {
    title: "Check your inbox",
    description: "Enter the code we sent to finish signing in.",
    cta: "Verify and continue",
    switchLead: "Code not arriving?",
    switchAction: "Send a new one",
  },
} as const;

export function AuthCard({
  mode = "signin",
  email,
  codeLength = 6,
  onComplete,
  onResend,
  layout = "stacked",
  providers = ["google", "apple", "github"],
  title,
  description,
  media,
  logo,
  centered = false,
  confirmPassword = false,
  footnote,
  onSubmit,
  onProvider,
  switchHref = "#",
  headingLevel = 1,
  className,
}: AuthCardProps) {
  const localize = useTemplateCopy();
  const TitleHeading = `h${headingLevel}` as const;
  const [remember, setRemember] = useState(true);
  const [code, setCode] = useState("");
  const copy = COPY[mode];
  const signup = mode === "signup";
  const verify = mode === "verify";

  const submit = (event: FormEvent<HTMLFormElement>) => {
    event.preventDefault();
    onSubmit?.(new FormData(event.currentTarget));
  };

  const social = (
    <div
      className={cx(
        layout === "stacked" && "flex flex-col gap-2.5",
        // Wraps rather than scrolls: six providers on a narrow card should
        // fall to a second row, not clip.
        layout === "inline" && "flex flex-wrap justify-center gap-2",
        // Equal columns that share the full width, so three providers read as
        // one row of controls rather than three loose squares.
        layout === "grid" && "grid grid-flow-col auto-cols-fr gap-2.5",
      )}
    >
      {providers.map((provider) => (
        <SocialButton
          key={provider}
          brand={provider}
          appearance="white"
          iconOnly={layout !== "stacked"}
          fullWidth={layout === "stacked"}
          // `iconOnly` fixes a square width; the grid needs it to stretch,
          // and `className` is last into `cx` so it wins.
          className={layout === "grid" ? "w-full" : undefined}
          aria-label={layout !== "stacked" ? `Continue with ${SOCIAL_PROVIDERS[provider].label}` : undefined}
          onClick={() => onProvider?.(provider)}
        >
          {`Continue with ${SOCIAL_PROVIDERS[provider].label}`}
        </SocialButton>
      ))}
    </div>
  );

  // The code step centres itself and carries a mark by default: it is a
  // single-purpose screen, and the icon is what says at a glance which one.
  // Left-aligned like the other two modes: a centred column with a hairline
  // was the reference's shape, and this one should read as the same family
  // as the sign-in card it follows, not as a different screen.
  const centerContent = centered;
  const mark =
    logo ??
    (verify ? (
      <RiMailCheckLine className="size-8 text-foreground-icon-primary" aria-hidden />
    ) : null);

  const body = (
    <>
      {mark ? (
        <div className={cx("mb-5 flex", centerContent ? "justify-center" : "justify-start")}>
          {mark}
        </div>
      ) : null}

      <div className={cx("flex flex-col gap-1.5", centerContent && "text-center")}>
        <TitleHeading className="text-title-2-medium text-text-primary">
          {title ?? copy.title}
        </TitleHeading>
        <p className="text-body-regular text-text-secondary">
          {description ??
            (verify && email ? (
              <>
                Enter the code we sent to{" "}
                <span className="text-body-medium text-text-primary">{email}</span>{" "}
                to finish signing in.
              </>
            ) : (
              copy.description
            ))}
        </p>
      </div>

      <form onSubmit={submit} className="mt-6 flex flex-col gap-4">
        {verify ? (
          <div className="flex flex-col gap-1.5">
            <span className="text-body-medium text-text-secondary">
              Verification code
            </span>
            <InputOtp
              value={code}
              onChange={setCode}
              onComplete={onComplete}
              length={codeLength}
              groupEvery={codeLength % 2 === 0 ? codeLength / 2 : undefined}
              aria-label="Verification code"
              className="justify-start"
            />
          </div>
        ) : null}

        {signup && !confirmPassword ? (
          <Input name="name" label="Full name" placeholder="Ada Lovelace" isRequired />
        ) : null}

        {verify ? null : (
        <Input
          name="email"
          type="email"
          label="Email"
          placeholder="you@company.com"
          autoComplete="email"
          hint={signup ? "We use this to contact you, and never share it." : undefined}
          isRequired
        />
        )}

        {verify ? null : signup && confirmPassword ? (
          // Stacked, full width: a password field pair is easier to fill at
          // full width than in two half-width columns, and it keeps the whole
          // form on one rhythm.
          <>
            <Input
              name="password"
              type="password"
              label="Password"
              placeholder="At least 8 characters"
              autoComplete="new-password"
              isRequired
            />
            <Input
              name="confirmPassword"
              type="password"
              label="Confirm password"
              placeholder="Repeat your password"
              autoComplete="new-password"
              isRequired
            />
          </>
        ) : (
          <Input
            name="password"
            type="password"
            label="Password"
            placeholder={signup ? "At least 8 characters" : "Enter your password"}
            autoComplete={signup ? "new-password" : "current-password"}
            isRequired
          />
        )}

        {signup || verify ? null : (
          <div className="flex items-center justify-between">
            <Checkbox size="sm" isSelected={remember} onChange={setRemember}>
              Remember me
            </Checkbox>
            <LinkButton href="#">Forgot password?</LinkButton>
          </div>
        )}

        <Button type="submit" className="w-full">
          {copy.cta}
        </Button>

        {/* The split layout carries its terms line under the card instead,
            through `footnote`, so it does not crowd the CTA. */}
        {signup && !footnote ? (
          <p className="text-caption-1-regular text-text-tertiary">
            By creating an account you agree to our Terms of Service and Privacy Policy.
          </p>
        ) : null}
      </form>

      {/* Providers always follow the form, in every layout: the email fields
          are the path this card is built around, and a bank of provider
          buttons above them buries the thing people came to fill in. The
          code step shows none — the visitor has already picked a method. */}
      {!verify && providers.length > 0 ? (
        <>
          <div className="my-5">
            <Divider>or continue with</Divider>
          </div>
          {social}
        </>
      ) : null}

      {/* Resend is an action, not a destination, so on the code step the
          footer is a button. `LinkButton` renders one when given no href. */}
      {verify ? (
        <p className="mt-6 text-center text-body-regular text-text-secondary">
          {copy.switchLead}{" "}
          <LinkButton onClick={onResend}>{copy.switchAction}</LinkButton>
        </p>
      ) : (
        <p className="mt-6 text-center text-body-regular text-text-secondary">
          {copy.switchLead} <LinkButton href={switchHref}>{copy.switchAction}</LinkButton>
        </p>
      )}
    </>
  );

  const card = media ? (
    <div
      className={cx(
        "grid w-full max-w-[880px] overflow-hidden rounded-3xl border border-border-button-default bg-background-primary-default shadow-xs md:grid-cols-2 dark:bg-background-secondary-default",
        className,
      )}
    >
      <div className="flex flex-col p-6 sm:p-8">{body}</div>
      {/* Hidden rather than stacked below `md`: a tall image above the fields
          pushes the form off a phone screen for no gain. */}
      <div className="relative hidden bg-background-secondary-default md:block">{media}</div>
    </div>
  ) : (
    <div
      className={cx(
        "flex w-full max-w-[400px] flex-col rounded-3xl border border-border-button-default bg-background-primary-default p-6 shadow-xs sm:p-8 dark:bg-background-secondary-default",
        className,
      )}
    >
      {body}
    </div>
  );

  if (!footnote) return localize(card);

  return localize(
    <div className="flex w-full flex-col items-center gap-4">
      {card}
      <p className="max-w-[520px] text-center text-caption-1-regular text-text-tertiary">
        {footnote}
      </p>
    </div>
  );
}
```

---

## 16. Central de notificações

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/notification-center |
| **Instalação** | `npx boardui@latest add notification-center` |
| **Registry JSON** | https://www.boardui.com/r/notification-center.json |

> Uma caixa de entrada completa de atividade com três abas de filtro animadas, linhas de tempo agrupadas, estados não lidos, avatar e status visuais, ações opcionais em linha, comportamento de marca-tudo-leitura, e um estado vazio composto.

### Uso

```tsx
"use client";

import { NotificationCenter } from "@/components/application/notification-center/notification-center";

const notifications = [
  {
    id: "mention-notes",
    category: "mentions",
    group: "Today",
    title: "Livia mentioned you",
    description: "Can you review the new empty state before we ship?",
    timestamp: "2m",
    unread: true,
    avatar: { src: "/avatars/livia-saris.webp", alt: "Livia Saris" },
    actions: [
      { id: "reply", label: "Reply", variant: "primary" },
      { id: "view", label: "View thread", variant: "secondary" },
    ],
  },
  {
    id: "backup-ready",
    category: "system",
    group: "Today",
    title: "Workspace backup is ready",
    description: "The latest backup finished successfully.",
    timestamp: "18m",
    unread: true,
    status: "success",
  },
];

export function Example() {
  return (
    <NotificationCenter
      notifications={notifications}
      onAction={(notificationId, actionId) => {
        console.log(notificationId, actionId);
      }}
    />
  );
}
```

### Código-fonte

```tsx
// components/application/notification-center/notification-center.tsx
"use client";

import { useTemplateCopy } from "@/components/foundations/template-copy/template-copy";

import type { ComponentType, HTMLAttributes, Ref } from "react";
import { useMemo, useState } from "react";
import {
  RiCheckboxCircleFill,
  RiErrorWarningFill,
  RiInformationFill,
  RiNotification3Fill,
  RiNotificationOffLine,
} from "@remixicon/react";
import { Avatar, type AvatarProps } from "@/components/base/avatar/avatar";
import { Button, type ButtonProps } from "@/components/base/buttons/button";
import {
  SegmentedControl,
  SegmentedControlItem,
} from "@/components/base/segmented-control/segmented-control";
import { cx, sortCx } from "@/utils/cx";

export type NotificationCenterTab = "all" | "mentions" | "system";
export type NotificationCenterCategory = Exclude<NotificationCenterTab, "all"> | "activity";
export type NotificationCenterStatus = "neutral" | "information" | "success" | "error";

type IconComponent = ComponentType<{
  className?: string;
  "aria-hidden"?: boolean | "true" | "false";
}>;

export type NotificationCenterAction = {
  id: string;
  label: string;
  variant?: ButtonProps["variant"];
};

export type NotificationCenterItem = {
  id: string;
  category: NotificationCenterCategory;
  group: string;
  title: string;
  description: string;
  timestamp: string;
  unread?: boolean;
  status?: NotificationCenterStatus;
  icon?: IconComponent;
  avatar?: Pick<AvatarProps, "src" | "alt" | "initials" | "color">;
  actions?: NotificationCenterAction[];
};

export interface NotificationCenterProps
  extends Omit<HTMLAttributes<HTMLDivElement>, "onChange"> {
  notifications: NotificationCenterItem[];
  defaultTab?: NotificationCenterTab;
  tab?: NotificationCenterTab;
  onTabChange?: (tab: NotificationCenterTab) => void;
  onAction?: (notificationId: string, actionId: string) => void;
  title?: string;
  emptyMessage?: string;
  ref?: Ref<HTMLDivElement>;
}

const STATUS_ICON: Record<NotificationCenterStatus, IconComponent> = {
  neutral: RiNotification3Fill,
  information: RiInformationFill,
  success: RiCheckboxCircleFill,
  error: RiErrorWarningFill,
};

const styles = sortCx({
  status: {
    neutral: "bg-background-tertiary-default text-text-secondary",
    information:
      "bg-notification-information-background text-notification-information-foreground",
    success: "bg-notification-success-background text-notification-success-foreground",
    error: "bg-notification-error-background text-notification-error-foreground",
  },
});

const TABS: { id: NotificationCenterTab; label: string }[] = [
  { id: "all", label: "All" },
  { id: "mentions", label: "Mentions" },
  { id: "system", label: "System" },
];

function NotificationVisual({ item }: { item: NotificationCenterItem }) {
  const localize = useTemplateCopy();
  if (item.avatar) {
    return localize(<Avatar {...item.avatar} size="lg" className="size-10" />);
  }

  const status = item.status ?? "neutral";
  const Icon = item.icon ?? STATUS_ICON[status];

  return localize((
    <span
      className={cx(
        "flex size-10 shrink-0 items-center justify-center rounded-full",
        styles.status[status],
      )}
    >
      <Icon className="size-5" aria-hidden />
    </span>
  ));
}

function TabLabel({
  label,
  count,
}: {
  label: string;
  count: number;
}) {
  const localize = useTemplateCopy();
  return localize((
    <span className="inline-flex items-center gap-1.5">
      {label}
      <span className="inline-flex min-w-5 items-center justify-center rounded-sm bg-badge-neutral-background px-1 py-px text-caption-1-medium text-text-secondary">
        {count}
      </span>
    </span>
  ));
}

export function NotificationCenter({
  notifications,
  defaultTab = "all",
  tab,
  onTabChange,
  onAction,
  title = "Notifications",
  emptyMessage = "You’re all caught up.",
  className,
  ref,
  ...props
}: NotificationCenterProps) {
  const localize = useTemplateCopy();
  const [internalTab, setInternalTab] = useState<NotificationCenterTab>(defaultTab);
  const [readIds, setReadIds] = useState<Set<string>>(() => new Set());
  const activeTab = tab ?? internalTab;

  const setTab = (nextTab: NotificationCenterTab) => {
    if (tab === undefined) setInternalTab(nextTab);
    onTabChange?.(nextTab);
  };

  const isUnread = (item: NotificationCenterItem) => item.unread === true && !readIds.has(item.id);
  const unreadCount = notifications.filter(isUnread).length;

  const tabCounts = useMemo(
    () => ({
      all: notifications.length,
      mentions: notifications.filter((item) => item.category === "mentions").length,
      system: notifications.filter((item) => item.category === "system").length,
    }),
    [notifications],
  );

  const visibleNotifications = useMemo(
    () =>
      activeTab === "all"
        ? notifications
        : notifications.filter((item) => item.category === activeTab),
    [activeTab, notifications],
  );

  const markAllRead = () => {
    setReadIds(new Set(notifications.filter((item) => item.unread).map((item) => item.id)));
  };

  return localize((
    <section
      ref={ref}
      aria-label={title}
      className={cx(
        "flex w-full max-w-[430px] flex-col overflow-hidden rounded-3xl border border-border-button-default bg-notification-center-background shadow-dropdown",
        className,
      )}
      {...props}
    >
      <div className="flex flex-col gap-3 p-4 pb-1.5">
        <div className="flex items-start justify-between gap-4">
          <div className="flex min-w-0 flex-col gap-0.5">
            <h2 className="text-title-3-medium text-text-primary">{title}</h2>
            <p className="text-body-regular text-text-secondary">
              {unreadCount === 0 ? "No unread notifications" : `${unreadCount} unread`}
            </p>
          </div>
          <Button
            variant="ghost"
            size="small"
            onClick={markAllRead}
            disabled={unreadCount === 0}
          >
            Mark all read
          </Button>
        </div>

        <SegmentedControl
          aria-label="Notification category"
          selectedKeys={[activeTab]}
          onSelectionChange={(keys) => {
            const next = [...(keys as Set<string>)][0] as NotificationCenterTab | undefined;
            if (next) setTab(next);
          }}
          className="flex w-full"
        >
          {TABS.map(({ id, label }) => (
            <SegmentedControlItem
              key={id}
              id={id}
              className="flex-1"
            >
              <TabLabel label={label} count={tabCounts[id]} />
            </SegmentedControlItem>
          ))}
        </SegmentedControl>
      </div>

      <div className="bg-notification-center-background p-1.5">
        <div className="overflow-hidden rounded-2xl bg-background-secondary-default">
          <div className="max-h-[516px] overflow-y-auto overscroll-contain bg-background-secondary-default p-2">
            {visibleNotifications.length === 0 ? (
              <div className="flex min-h-64 flex-col items-center justify-center gap-2 rounded-2xl bg-background-primary-default px-6 text-center">
                <span className="flex size-11 items-center justify-center rounded-full bg-background-secondary-default text-foreground-icon-secondary">
                  <RiNotificationOffLine className="size-5" aria-hidden />
                </span>
                <p className="text-body-medium text-text-primary">{emptyMessage}</p>
                <p className="max-w-64 text-body-regular text-text-secondary">
                  New activity will appear here when it arrives.
                </p>
              </div>
            ) : (
              <div className="flex flex-col gap-2">
                {visibleNotifications.map((item) => {
                  const unread = isUnread(item);
                  return (
                    <article
                      key={item.id}
                      className="group/item relative flex gap-3 rounded-notification-card bg-background-primary-default px-3 py-3"
                    >
                      <NotificationVisual item={item} />
                      <div className="flex min-w-0 flex-1 flex-col gap-0.5">
                        <div className="flex min-w-0 items-start justify-between gap-3">
                          <p className="min-w-0 text-body-medium text-text-primary">{item.title}</p>
                          <div className="flex shrink-0 items-center gap-2">
                            <span className="text-caption-1-medium whitespace-nowrap text-text-tertiary">
                              {item.timestamp}
                            </span>
                            {unread ? (
                              <span
                                className="size-2 rounded-full bg-accent-500"
                                aria-label="Unread"
                              />
                            ) : null}
                          </div>
                        </div>
                        <p className="text-body-regular text-text-secondary">{item.description}</p>
                        {item.actions?.length ? (
                          <div className="mt-1.5 flex flex-wrap items-center gap-2">
                            {item.actions.map((action) => (
                              <Button
                                key={action.id}
                                size="small"
                                variant={action.variant ?? "secondary"}
                                onClick={() => {
                                  setReadIds((current) => new Set(current).add(item.id));
                                  onAction?.(item.id, action.id);
                                }}
                              >
                                {action.label}
                              </Button>
                            ))}
                          </div>
                        ) : null}
                      </div>
                    </article>
                  );
                })}
              </div>
            )}
          </div>
        </div>
      </div>
    </section>
  ));
}
```

---

## 17. Modal de configurações

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/settings-modal |
| **Instalação** | `npx boardui@latest add settings-modal` |
| **Registry JSON** | https://www.boardui.com/r/settings-modal.json |

> Uma janela de configuração de nível de aplicativo controlada com as vistas Geral, Perfil, Ferramentas e Armazenamento. Ele portais para o corpo do documento, possui a sua navegação de página interna, e deixa o gatilho e o estado aberto para qualquer página, barra lateral ou menu de conta que o instale.

### Uso

```tsx
"use client";

import { useState } from "react";
import { RiSettingsLine } from "@remixicon/react";
import { SettingsModal } from "@/components/application/settings/settings-modal";
import { Button } from "@/components/base/buttons/button";

export function SettingsTrigger() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <Button
        variant="secondary"
        leadingIcon={RiSettingsLine}
        onClick={() => setIsOpen(true)}
      >
        Open settings
      </Button>
      <SettingsModal
        isOpen={isOpen}
        onClose={() => setIsOpen(false)}
      />
    </>
  );
}
```

> O código-fonte deste componente não veio no material de referência. Instale com `npx boardui@latest add settings-modal` para obtê-lo.

---

## 18. Cards de indicadores

| | |
|---|---|
| **Categoria** | component |
| **URL** | https://www.boardui.com/pt-br/components/stat-cards |
| **Instalação** | `npx boardui@latest add stat-cards` |
| **Registry JSON** | https://www.boardui.com/r/stat-cards.json |

> Cartões KPI para cabeçalhos de painel, em dois looks - a linha compacta que os modelos de painel usam, e uma variante de rodapé com um ladrilho de ícones gradiente, uma dica de info opcional, um valor de tamanho de exibição, e uma faixa de rodapé carregando a legenda de comparação e uma pílula delta.

### Uso

```tsx
import { StatCards } from "@/components/application/dashboard/stat-cards";

export function Example() {
  // Four KPI cards with gradient icon tiles, info tooltips, and a
  // footer band carrying the comparison caption and delta pill.
  return <StatCards variant="footer" />;
}
```

### Código-fonte

```tsx
// components/application/dashboard/stat-cards.tsx
"use client";

import { useTemplateCopy } from "@/components/foundations/template-copy/template-copy";

import { useState, type ComponentType } from "react";
import {
  RiArrowDownCircleFill,
  RiArrowUpCircleFill,
  RiBox3Line,
  RiChatSmile2Line,
  RiCoinsFill,
  RiGroupFill,
  RiGroupLine,
  RiIndeterminateCircleFill,
  RiInformationFill,
  RiRefund2Fill,
  RiShoppingBasket2Fill,
  RiShoppingBasketLine,
} from "@remixicon/react";
import { Focusable } from "react-aria-components";
import { Chip } from "@/components/base/badges/chip";
import { Tooltip, TooltipTrigger } from "@/components/base/tooltip/tooltip";
import { cx } from "@/utils/cx";

/**
 * Figma source: Board UI → dashboard 1 → Frame 20 (node 3731:3160) for the
 * plain cards; the footer variant follows the same inner-tile recipe as the
 * recent hires card.
 *
 * KPI stat cards in two looks:
 *
 *   plain   icon tile, label, value, delta chip — the compact dashboard row
 *   footer  tinted gradient icon tile beside the label (plus an optional
 *           info tooltip), a display-size value, and a white footer band
 *           carrying the comparison caption and a delta pill
 */

type IconComponent = ComponentType<{
  className?: string;
  "aria-hidden"?: boolean | "true" | "false";
}>;

export type StatCardsVariant = "plain" | "footer";

/** Tint of the footer variant's gradient icon tile. */
export type StatTone = "blue" | "orange" | "purple" | "pink" | "sky" | "emerald";

export type Stat = {
  icon: IconComponent;
  label: string;
  value: string;
  delta: string;
  deltaColor: "lime" | "rose" | "neutral";
  /** Footer variant: icon tile tint (defaults to blue). */
  tone?: StatTone;
  /** Footer variant: comparison caption in the band ("From last month"). */
  caption?: string;
  /** Footer variant: shows an info glyph with this text on hover. */
  hint?: string;
};

const DEFAULT_STATS: Stat[] = [
  { icon: RiGroupLine, label: "Customers", value: "14,592", delta: "+5.3%", deltaColor: "lime" },
  { icon: RiBox3Line, label: "Unit sold", value: "385", delta: "-2.1%", deltaColor: "rose" },
  { icon: RiShoppingBasketLine, label: "Orders", value: "1,394", delta: "0.00%", deltaColor: "neutral" },
  { icon: RiChatSmile2Line, label: "Support tickets", value: "708", delta: "+12.8%", deltaColor: "lime" },
];

const DEFAULT_FOOTER_STATS: Stat[] = [
  {
    icon: RiCoinsFill,
    label: "Total revenue",
    value: "$152,313.92",
    delta: "16%",
    deltaColor: "lime",
    tone: "blue",
    hint: "Gross revenue across every channel this month, before refunds. The change is against the same days last month.",
  },
  {
    icon: RiShoppingBasket2Fill,
    label: "Total orders",
    value: "25,162",
    delta: "20%",
    deltaColor: "lime",
    tone: "orange",
    hint: "Checkouts completed this month, repeat purchases included. The change is against the same days last month.",
  },
  {
    icon: RiGroupFill,
    label: "New customers",
    value: "3,847",
    delta: "8.1%",
    deltaColor: "lime",
    tone: "purple",
    hint: "People who bought for the first time this month. The change is against the same days last month.",
  },
  {
    icon: RiRefund2Fill,
    label: "Refunds",
    value: "$4,209.44",
    delta: "2.4%",
    deltaColor: "rose",
    tone: "pink",
    hint: "Value of orders refunded this month. Down is good here, so the change reads in red when refunds rise.",
  },
];

/** Gradient stops for the footer variant's icon tile, keyed by tone. */
const TILE_TONES: Record<StatTone, string> = {
  blue: "from-blue-500 to-blue-600",
  orange: "from-orange-400 to-orange-500",
  purple: "from-purple-500 to-purple-600",
  pink: "from-pink-500 to-pink-600",
  sky: "from-sky-400 to-sky-500",
  emerald: "from-emerald-500 to-emerald-600",
};

const DELTA_STYLES: Record<
  Stat["deltaColor"],
  { icon: IconComponent; className: string; pill: string }
> = {
  lime: {
    icon: RiArrowUpCircleFill,
    className: "text-status-lime-text",
    pill: "bg-status-lime-background",
  },
  rose: {
    icon: RiArrowDownCircleFill,
    className: "text-status-rose-text",
    pill: "bg-status-rose-background",
  },
  neutral: {
    icon: RiIndeterminateCircleFill,
    className: "text-text-secondary",
    pill: "bg-background-secondary-default",
  },
};

/** Tinted pill with a direction glyph — the footer band's delta readout, in
 *  the same lime and rose the chart cards use for their trend chips. */
function DeltaPill({ delta, deltaColor }: Pick<Stat, "delta" | "deltaColor">) {
  const localize = useTemplateCopy();
  const { icon: Icon, className, pill } = DELTA_STYLES[deltaColor];
  return localize((
    <span
      className={cx(
        "flex shrink-0 items-center gap-1 rounded-full py-0.5 pe-2 ps-1",
        pill,
      )}
    >
      <Icon className={cx("size-4 shrink-0", className)} aria-hidden />
      <span className={cx("text-body-medium whitespace-nowrap tabular-nums", className)}>
        {delta}
      </span>
    </span>
  ));
}

/** Bare info glyph with a tooltip — the footer header's trailing control.
 *  Opens on hover and focus as tooltips do, and on click as well, since a
 *  glyph this small reads as a button and gets tapped. */
function StatHint({ label, hint }: { label: string; hint: string }) {
  const localize = useTemplateCopy();
  const [open, setOpen] = useState(false);
  return localize((
    <TooltipTrigger delay={200} isOpen={open} onOpenChange={setOpen}>
      <Focusable>
        <button
          type="button"
          aria-label={`About ${label}`}
          onClick={() => setOpen((isOpen) => !isOpen)}
          className="flex shrink-0 cursor-pointer items-center justify-center rounded-full text-foreground-icon-secondary outline-none transition-colors duration-150 ease hover:text-foreground-icon-primary focus-visible:ring-2 focus-visible:ring-border-focus-ring"
        >
          <RiInformationFill className="size-5" aria-hidden />
        </button>
      </Focusable>
      <Tooltip size="md">{hint}</Tooltip>
    </TooltipTrigger>
  ));
}

function PlainStatCard({ stat }: { stat: Stat }) {
  const localize = useTemplateCopy();
  return localize((
    <section className="flex h-[132px] min-w-0 flex-col items-start justify-between rounded-2xl bg-background-secondary-default p-4">
      <span className="flex items-center rounded-md bg-stat-card-icon-background p-1.5">
        <stat.icon className="size-5 shrink-0 text-foreground-icon-primary" aria-hidden />
      </span>
      <div className="flex w-full flex-col gap-0.5">
        <p className="w-full text-body-medium text-text-secondary">{stat.label}</p>
        <div className="flex w-full flex-wrap items-center gap-2">
          <p className="text-title-1-medium whitespace-nowrap text-text-primary">{stat.value}</p>
          <Chip variant="bold" color={stat.deltaColor}>
            {stat.delta}
          </Chip>
        </div>
      </div>
    </section>
  ));
}

function FooterStatCard({ stat }: { stat: Stat }) {
  const localize = useTemplateCopy();
  return localize((
    <section className="flex min-w-0 flex-col rounded-2xl bg-background-secondary-default p-2">
      {/* Icon tile + optional info glyph, both hanging from the same top inset */}
      <div className="flex w-full items-start justify-between gap-2.5 p-2">
        <span
          className={cx(
            "flex size-10 shrink-0 items-center justify-center rounded-2lg bg-linear-to-b",
            TILE_TONES[stat.tone ?? "blue"],
          )}
        >
          <stat.icon className="size-5 shrink-0 text-white" aria-hidden />
        </span>
        {stat.hint && <StatHint label={stat.label} hint={stat.hint} />}
      </div>

      {/* Label sits directly over the number, as on the plain cards */}
      <div className="flex flex-col gap-0.5 px-2 pt-2.5 pb-3.5">
        <p className="truncate text-body-medium text-text-secondary">{stat.label}</p>
        <p className="text-display-4-medium whitespace-nowrap text-text-primary tabular-nums">
          {stat.value}
        </p>
      </div>

      {/* Footer band: comparison caption + delta pill on an inner tile */}
      <div className="mt-auto flex w-full items-center justify-between gap-2 rounded-2lg bg-background-inner-default py-1.5 pe-1.5 ps-2.5 shadow-card">
        <p className="truncate text-body-regular text-text-secondary">
          {stat.caption ?? "From last month"}
        </p>
        <DeltaPill delta={stat.delta} deltaColor={stat.deltaColor} />
      </div>
    </section>
  ));
}

export function StatCards({
  variant = "plain",
  stats,
  count,
  columns = 4,
  className,
}: {
  variant?: StatCardsVariant;
  /** KPI cards to render; defaults to demo metrics matching the variant. */
  stats?: Stat[];
  /** How many KPI cards to render (from the start of the list). */
  count?: number;
  /** Columns at the widest breakpoint - 2 keeps the grid two-up for
   *  narrower hosts (docs previews, split layouts), 1 pins a single
   *  column at every width. */
  columns?: 1 | 2 | 4;
  className?: string;
} = {}) {
  const localize = useTemplateCopy();
  const items =
    stats ?? (variant === "footer" ? DEFAULT_FOOTER_STATS : DEFAULT_STATS);
  return localize((
    <div
      className={cx(
        "grid w-full gap-4",
        // The footer cards carry a display-size value, so they go one per
        // row on phones where the plain cards still fit two up.
        columns === 1
          ? "grid-cols-1"
          : variant === "footer"
            ? "grid-cols-1 sm:grid-cols-2"
            : "grid-cols-2",
        columns === 4 && (variant === "footer" ? "xl:grid-cols-4" : "lg:grid-cols-4"),
        className,
      )}
    >
      {items.slice(0, count ?? items.length).map((stat) =>
        variant === "footer" ? (
          <FooterStatCard key={stat.label} stat={stat} />
        ) : (
          <PlainStatCard key={stat.label} stat={stat} />
        ),
      )}
    </div>
  ));
}
```
