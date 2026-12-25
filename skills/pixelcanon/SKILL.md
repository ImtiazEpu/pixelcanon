---
name: pixelcanon
description: UI design rules with exact values for design tokens, avatars, icons, buttons, toolbars, shadows, layout, typography, spacing, forms, alignment, balance, color, contrast, gradients, toasts, feedback, skeletons, dark mode, screen states, responsive layouts, empty space, borders, badges, cards, tables, share dialogs, team pages, payments, billing, editors, search and filters, onboarding, permission prompts, charts, tree views, AI prompt inputs, checkout, voice messages, command palettes, selection controls, sheets and dialogs, view transitions, success states, kanban boards, pricing, calendars, chat, landing pages, dense tools, dashboards, corner radius, number formatting, double submits, copy buttons, scroll position, resizable panels, pull to refresh, bulk actions, disabled buttons, hover and touch, long content, settings pages, autosave, inline editing, destructive actions, and size, gap and gray scales. Use when building, styling, reviewing or auditing any web or app UI.
---

# PixelCanon

Concrete UI rules with exact values. Use them as defaults when building UI and as a checklist when reviewing it.

## How to use

1. Find the topics the work touches in the table below.
2. Read only those reference files before writing or reviewing UI code.
3. Apply the rules using the project's existing tokens, components and framework. Don't add a parallel system.
4. Before finishing, run through the checklist in each file you read.

Order of priority when rules conflict: the user's request, then the project's own design system, then accessibility requirements, then these references. Accessibility comes before a project style when the style would make the UI unusable; say so when that happens.

In each file, "Rules" holds the core rules, and "Implementation notes" covers accessibility, responsive and edge-case advice.

## Workflows

When the request matches one of these, or starts with its name, read that file and follow it. For example, `/pixelcanon audit src/pages/Settings.tsx`.

| Request | Follow |
|---|---|
| `audit`: find problems in existing UI | [audit.md](workflows/audit.md) |
| `design`: plan and build a new screen or component | [design.md](workflows/design.md) |
| `review`: check UI changes before merging | [review.md](workflows/review.md) |
| `restyle`: improve the look without changing behavior | [restyle.md](workflows/restyle.md) |

For other UI work, such as a small fix, use the steps above.

## Topics

| Working on | Read |
|---|---|
| New design systems, theme files, hardcoded values, corner radius | [design-tokens.md](references/design-tokens.md) |
| Avatars, member lists, presence dots, avatar stacks | [avatars.md](references/avatars.md) |
| Icons, icon libraries, icon buttons, navigation icons | [icons.md](references/icons.md) |
| Buttons, labels, loading, focus and disabled states | [buttons.md](references/buttons.md) |
| Toolbars, menus, editors, too many options | [toolbars.md](references/toolbars.md) |
| Shadows, elevation, cards, menus, dialogs | [shadows.md](references/shadows.md) |
| Landing pages, articles, headings, search results | [content-layout.md](references/content-layout.md) |
| Choosing a font, web font loading, template look | [font-choice.md](references/font-choice.md) |
| Font sizes, headings, weights, typography tokens | [type-scale.md](references/type-scale.md) |
| Body text, line length, line height, docs, emails | [readable-text.md](references/readable-text.md) |
| Any layout, spacing tokens, inconsistent gaps | [spacing-scale.md](references/spacing-scale.md) |
| Forms, labels, captions, label and value rows | [form-spacing.md](references/form-spacing.md) |
| Text fields, validation, focus rings, mobile keyboards | [text-inputs.md](references/text-inputs.md) |
| Layout edges, grids, table column alignment | [alignment.md](references/alignment.md) |
| Page composition, visual weight, lopsided layouts | [visual-balance.md](references/visual-balance.md) |
| Palettes, accent colors, tinted grays, busy screens | [color-balance.md](references/color-balance.md) |
| Text and icon contrast, gray text, text on images | [color-contrast.md](references/color-contrast.md) |
| Gradients, banding, text on gradients | [gradients.md](references/gradients.md) |
| Toasts, snackbars, Undo, temporary messages | [toasts.md](references/toasts.md) |
| Likes, toggles, pending states, slow requests, offline changes | [instant-feedback.md](references/instant-feedback.md) |
| Dark themes, surfaces, text, accents, images | [dark-mode-depth.md](references/dark-mode-depth.md) |
| Skeletons, shimmer, spinners, layout shift | [skeletons.md](references/skeletons.md) |
| Loading, empty, error, offline and no-access states | [screen-states.md](references/screen-states.md) |
| Phones, breakpoints, touch targets, tables on small screens | [responsive-layouts.md](references/responsive-layouts.md) |
| Dashboards, density, focus, line length | [empty-space.md](references/empty-space.md) |
| Borders, dividers, settings lists, table lines, inputs | [borders.md](references/borders.md) |
| Project lists, card grids, app dashboards | [overview-cards.md](references/overview-cards.md) |
| Status badges, state labels, status columns | [status-badges.md](references/status-badges.md) |
| Data tables, long lists, density settings | [table-density.md](references/table-density.md) |
| Share dialogs, invites, roles, public links | [share-dialogs.md](references/share-dialogs.md) |
| Team settings, member lists, seats, invites, roles | [team-members.md](references/team-members.md) |
| Balances, transactions, transfers, checkout, payment cards | [money-screens.md](references/money-screens.md) |
| Comparing free UI fonts, tabular numbers, font licenses | [ui-fonts.md](references/ui-fonts.md) |
| Billing settings, invoices, plan changes, cancellation | [billing-pages.md](references/billing-pages.md) |
| New documents, editors, placeholders, slash commands | [blank-pages.md](references/blank-pages.md) |
| Search, filters, booking flows, map and list views | [search-flows.md](references/search-flows.md) |
| Onboarding, product tours, setup checklists, tips | [first-run.md](references/first-run.md) |
| Notification, camera and location permissions | [permission-prompts.md](references/permission-prompts.md) |
| Bar and line charts, trends, reports | [charts.md](references/charts.md) |
| File explorers, folders, nested lists | [tree-views.md](references/tree-views.md) |
| AI chat boxes, message composers, attachments | [prompt-inputs.md](references/prompt-inputs.md) |
| Payment forms, card fields, order summaries | [checkout.md](references/checkout.md) |
| Voice notes, audio recording and playback | [voice-messages.md](references/voice-messages.md) |
| Cmd+K menus, launchers, quick search | [command-palettes.md](references/command-palettes.md) |
| Switches, checkboxes, radio buttons, dropdowns, settings | [selection-controls.md](references/selection-controls.md) |
| Bottom sheets, modals, drawers, confirmations | [sheets-dialogs.md](references/sheets-dialogs.md) |
| Page transitions, list reordering, theme switch animation | [view-transitions.md](references/view-transitions.md) |
| Confirmation pages, receipts, saved messages | [success-states.md](references/success-states.md) |
| Task boards, pipelines, drag and drop | [kanban-boards.md](references/kanban-boards.md) |
| Card grids, panels, nested boxes | [cards.md](references/cards.md) |
| Plans, tiers, monthly and annual prices | [pricing-pages.md](references/pricing-pages.md) |
| Week and day views, scheduling, booking | [calendars.md](references/calendars.md) |
| Team chat, messaging, comments | [chat-threads.md](references/chat-threads.md) |
| Home pages, hero sections, pages that look generated | [landing-pages.md](references/landing-pages.md) |
| Issue trackers, admin tools, all-day apps | [dense-tools.md](references/dense-tools.md) |
| KPI cards, analytics home, dashboards that look generated | [dashboards.md](references/dashboards.md) |
| Table cells, sorting, fixed columns, row actions | [data-tables.md](references/data-tables.md) |
| Tables in narrow spaces | [tables-on-phones.md](references/tables-on-phones.md) |
| Border radius, nested corners, rings | [corner-radius.md](references/corner-radius.md) |
| Unread counts, dots on icons, navigation badges | [notification-badges.md](references/notification-badges.md) |
| Amounts, metrics, relative times, currency | [number-formatting.md](references/number-formatting.md) |
| Pay and order buttons, double submits, retries | [submit-once.md](references/submit-once.md) |
| Copy to clipboard, API keys, code blocks | [copy-buttons.md](references/copy-buttons.md) |
| Back navigation, anchor links, sticky headers, infinite scroll | [scroll-position.md](references/scroll-position.md) |
| Split views, sidebars, draggable dividers | [resizable-panels.md](references/resizable-panels.md) |
| Refresh gestures on touch screens | [pull-to-refresh.md](references/pull-to-refresh.md) |
| Multi-select, select all, bulk delete | [bulk-actions.md](references/bulk-actions.md) |
| Disabled submit buttons, missing fields, busy buttons | [disabled-buttons.md](references/disabled-buttons.md) |
| Hover actions on touch screens, sticky hover | [hover-and-touch.md](references/hover-and-touch.md) |
| Long names, file names, emails, links, real data | [long-content.md](references/long-content.md) |
| Settings, preferences, delete workspace | [settings-pages.md](references/settings-pages.md) |
| Autosave, drafts, offline edits, unsaved changes | [autosave.md](references/autosave.md) |
| Click to edit titles, cells and labels | [inline-editing.md](references/inline-editing.md) |
| Delete buttons, confirmation dialogs, closing accounts | [destructive-actions.md](references/destructive-actions.md) |
| Near-duplicate sizes, gaps and grays | [clear-differences.md](references/clear-differences.md) |

For a full page or a general UI review, start with color-contrast, type-scale, spacing-scale, color-balance, clear-differences, alignment, empty-space, form-spacing, borders, screen-states and responsive-layouts, then add the topics for the components on the page.

## Quick values

- Tokens: name colors by role, such as `--primary`. Nested corners: outer radius = inner radius + padding.
- Spacing scale: 4, 8, 16, 24, 32 and 48px. Most screens need only 8, 16 and 32px.
- Form spacing: label 8px from its field, 24px from the field above.
- Inputs: visible label, 44px tall, 16px text, 2px focus ring with a 2px offset, errors after leaving the field.
- Groups: space around is at least 2x the space inside.
- Left edges: 1 main, 3 at most. Never 1 to 4px apart.
- Color: about 60% neutral, 30% surfaces and 10% accent, with three accent elements at most.
- Contrast: 4.5:1 for text and placeholders, 3:1 for large text, icons and input borders. Use solid grays.
- Gradients: blend far-apart hues with `in oklch` or a middle stop. Text passes at the worst point.
- Balance: no half of the screen holds more than about 60% of the visual mass.
- Shadows: straight down, two layers at about 8% in a tinted near-black. Contact `0 1px 2px`, plus lift: card `0 4px 8px`, menu `0 12px 24px`, dialog `0 24px 48px`. In dark mode, use lighter surfaces and a 1px light top edge.
- Font: chosen to fit the product, really loaded, one family and two weights.
- Type scale: 16, 20, 25, 31 and 39px, 5 sizes at most, weights 400 and 600.
- Text lines: 45 to 75 characters, line height 1.5 to 1.6, aligned left, 16px side margins on mobile.
- Tables: text left, numbers right, no vertical lines. Row height, padding and font: 52/16/15px, 40/12/14px or 32/8/13px.
- Dividers: 6 to 8% opacity. Input borders: at least 3:1 contrast.
- Buttons: 44px tap area, a verb and an object, one filled button, same width while loading, and a reason when disabled.
- Toolbars: 3 to 5 labeled tools, with the rest under "More".
- Icons: one set per product and one stroke width, matched to the label weight.
- Avatars: 24, 32, 40 or 64px.
- Close but not equal looks like a mistake: match values, or make them clearly different. Headings are at least 1.5x body, and gaps are equal or doubled.
- Overview cards: status as a dot and one word, the latest change, and one menu for actions.
- Status badges: 4 colors at most, a 12% tint, an icon, 22px high with 12px text.
- Money: the balance is the largest text, every amount has a sign, and a review step comes before sending.
- Instant feedback: update safe actions before the server replies. Never do this for payments or permanent deletion.
- Skeletons: match the shape and size of the real content, with 0px layout shift. The shimmer moves in the reading direction.
- States: design loading, empty, error and success. Layouts work at 320px wide.
- Number columns: `font-variant-numeric: tabular-nums`. Read a font's license before sharing its files.
- Billing: next charge first, today's cost before confirming, and a plain cancel link.
- New pages: cursor in the title, one hint line, and starting points that disappear at the first key.
- Search on phones: its own screen, one step at a time, and a live count on the filter button.
- First run: one question at most, a 3 to 5 step checklist, one tip at a time, and Skip in a fixed place.
- Permissions: ask after the action that needs it, one at a time, with a way back through Settings.
- Charts: bars start at 0, one accent, labels at the line ends, and 5 series at most.
- Trees: 16px per level, a guide line per open folder, and full keyboard control.
- Prompt boxes: a ring around the whole box, uploads in place, and Send becomes Stop.
- Checkout: total always in view, wallets first, one column, and the amount on the Pay button.
- Voice messages: feedback outside the thumb, a cancel line, a lock, and a way to record without holding.
- Command palettes: saved results at once, a thin loading line, and a bar that says what Enter does.
- Controls: a switch acts now, a checkbox waits for Save, radios up to 5, segments for 2 to 4.
- Containers: a sheet or drawer keeps the page, a dialog stops it. Sheets at 15, 50 or 92%, and one at a time.
- View transitions: the same name on both sides, unique names, and a plain change where unsupported.
- Success: name what happened, offer one next step, and keep payment receipts on a page.
- Boards: a lifted card, a placeholder as tall as the card, limits in the header, and a way to move without dragging.
- Cards: one item each, never nested. Border on white, shadow on gray, flat in panels.
- Pricing: one highlighted plan, only the differences, one filled button, and savings in money.
- Calendars: open at now, a 3px stripe with a 10% tint, 60px an hour, and overlapping events side by side.
- Chat: group within 2 minutes, 4px inside and 16px between groups, and never move the list while people read.
- Landing pages: an outcome headline, the real product, one main button, and proof that's never invented.
- Dense tools: 13px text, 32px rows, one accent, 80ms hover and 150ms at most.
- Dashboards: one main figure, no icon tiles or gradients, and every change names its comparison.
- Table cells: a dash for missing, never cut numbers, and row actions on hover, focus and touch.
- Tables on phones: identity, value and state in two lines, with the rest one tap away.
- Radius: 4, 8, 12, 16px or full. Inner = outer - padding, ring = radius + gap, square on an edge.
- Dark mode: near-black page, lighter surfaces for higher levels, no pure white text, and a calmer accent.
- Notification badges: cap at 99+, pin to the corner, one signal per row, and clear when seen.
- Numbers: right-aligned, equal-width digits, 3.4M with the exact value available, and "2h ago" only within a day.
- Submit once: block on the first tap, use one idempotency key per purchase, and unblock on the response.
- Copy buttons: a check only after it worked, back after 2 seconds, and always the raw value.
- Scroll: Back returns to the same item, `scroll-margin-top` for headings, and a footer people can reach.
- Resizable panels: 1px line with a 12px grab area, set limits, snap shut, and remember the width.
- Pull to refresh: a clear line, resistance, one ring that becomes the spinner, and another way to refresh.
- Bulk actions: say how many, keep the selection across pages, and offer Undo for 10 seconds.
- Disabled buttons: keep them enabled, explain on press, and move focus to the first problem.
- Hover: only inside `@media (hover: hover)`, never for the main action, and always with focus too.
- Long content: `min-width: 0` on the text, cut file names in the middle, and `overflow-wrap: anywhere` for links.
- Settings: preferences save at once, account details need Save, and dangerous actions sit last and apart.
- Autosave: save about 800ms after typing stops, and say Saved only when the server confirms.
- Inline editing: nothing moves, Enter saves, Escape cancels, and a failed save keeps the text.
- Destructive actions: undo when possible, name the action on the button, and use red for nothing else.
- Toasts: 4s plus 1s per 10 words, 3 at most.
