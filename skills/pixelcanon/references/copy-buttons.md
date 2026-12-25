# Copy buttons

- Applies to: copy buttons for API keys, links, code, IDs and commands

## Rules

Problem: a button that says "Copied" when the clipboard is empty is worse than one that does nothing, because people find out only when they paste.

1. **Confirm at once:** change to a check as soon as the copy works. It takes a moment, so a spinner only slows it down.
2. **Go back after 2 seconds:** then a second copy gives feedback again.
3. **Copy the raw value:** take it from the data, not from the text on screen, which can contain line breaks, spaces or an ellipsis.
4. **Say it out loud:** announce "Copied to clipboard" to screen readers.
5. **Never claim a copy that failed:** if it doesn't work, select the text and say how to copy it.

```js
async function copy(value) {
  try {
    await navigator.clipboard.writeText(value);
    return true;
  } catch {
    return false; // not allowed, or not a secure page
  }
}
```

| Part | Mistake | Fix |
|---|---|---|
| Confirmation | "Copied" before the copy finishes | After it succeeds |
| Check mark | Stays forever | Back to the copy icon after 2 seconds |
| API key | Copied with a line break from the page | The value from the data |
| Failure | A check anyway | "Couldn't copy. Press Ctrl+C.", with the text selected |

## How this fits with other topics

- For "Link copied" in sharing, see [share-dialogs.md](share-dialogs.md). For which text should be monospace, see [overview-cards.md](overview-cards.md).
- A change in the button is enough. Use a toast from [toasts.md](toasts.md) only when the button disappears, as in a menu.

## Implementation notes

- `navigator.clipboard` works only on secure pages (HTTPS or localhost) and after a click. On other pages it's undefined, and the code above returns `false`.
- `document.execCommand("copy")` is an old fallback. It's deprecated, and it returns `false` when it fails, so check the result.
- Copy directly in the click. If you fetch the value first, some browsers refuse, so load it before.
- Keep the button's width when "Copy" becomes "Copied".
- Give an icon button a name that says what it copies: "Copy API key".
- Put the announcement in a `role="status"` element that is already on the page. To announce a second copy, clear it first.
- If people press again within the 2 seconds, start the time again.
- Hide secret values by default, and let people copy without showing them. Don't write them to logs.
- For code, leave out line numbers and the `$` before commands.
- Let people select the text by hand as well.

## Checklist

- [ ] The check appears only after a successful copy
- [ ] The button returns after 2 seconds
- [ ] The pasted value is exactly the raw value
- [ ] Screen readers hear the result
- [ ] A failed copy is explained, with another way to do it
