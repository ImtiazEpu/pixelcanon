# Screen states

- Applies to: any screen or component that loads, saves or lists data

## Rules

Problem: many screens are designed only for perfect data, so waiting, empty and failed states are left to chance.

1. **Plan at least four states:** loading, empty, error and success. Add partial, offline and no permission where they can happen.
2. **Match the wait:** under about 1 second, show nothing extra. From 1 to 10 seconds, show a skeleton or spinner. Over 10 seconds, show progress and let people cancel or leave.
3. **Keep the layout still:** loading placeholders take the same space as the content that replaces them.
4. **Explain an empty screen:** say what will appear here, and give one action to start.
5. **Make errors useful:** say what happened, whether anything was lost, and what to do next. Always offer a way forward.

| State | Mistake | Fix |
|---|---|---|
| Loading | A full-page spinner for one slow card | A skeleton in that card, and the rest usable |
| Empty, first use | "No data" | "No invoices yet" and a "Create invoice" button |
| Empty after a search | The same message as first use | "No results for 'acme'" and "Clear search" |
| Error | "Something went wrong" | "We couldn't load your invoices. Your data is safe." and "Try again" |
| Partial | The whole page fails | Show what loaded, with an error in the part that didn't |
| No permission | A blank page or a missing button | Say who can give access |

## Research check

The time limits follow [Nielsen Norman Group's response time guidance](https://www.nngroup.com/articles/response-times-3-important-limits/): about 0.1 second feels instant, 1 second keeps a train of thought, and 10 seconds is the limit of attention.

## How this fits with other topics

- For what to show after success, see [success-states.md](success-states.md).
- For how to build skeletons, see [skeletons.md](skeletons.md).
- Safe actions don't need a loading state. See [instant-feedback.md](instant-feedback.md).
- For short confirmations, see [toasts.md](toasts.md). For field errors, see [text-inputs.md](text-inputs.md).

## Implementation notes

- Wait about 300ms before showing a spinner, so fast responses don't flash.
- When refreshing, keep the old data on screen and mark it as updating.
- Announce loading and results with `role="status"`, and set `aria-busy` on the part that's loading. Use `role="alert"` only for errors that need attention now.
- Stop or slow skeleton animation under `prefers-reduced-motion`.
- Keep what people typed when saving fails.
- Never show a raw error message or code alone. A reference code for support is fine as extra detail.
- Test with no items, one item, many items and very long text.

## Checklist

- [ ] Loading, empty, error and success are all designed
- [ ] First-use empty and no-results have different messages
- [ ] Errors say what to do next
- [ ] Nothing jumps when content arrives
- [ ] One failed part doesn't take down the screen
