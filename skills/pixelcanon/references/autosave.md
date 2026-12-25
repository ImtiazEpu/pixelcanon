# Autosave

- Applies to: documents, notes, long forms, anything that saves without a button

## Rules

Problem: the screen says "Saved" while the connection is gone, and three edits never left the browser.

1. **Wait for a pause:** save about 800ms after the last key, so six letters make one save.
2. **The status always tells the truth:** Editing, Saving, Saved, Offline or Couldn't save. "Saved" means the server confirmed.
3. **Keep edits while offline:** store them on the device, say how many are waiting, and send them in order when the connection returns.
4. **Never overwrite in silence:** if the same document changed in another tab or by someone else, merge the changes or ask.
5. **Warn before leaving only if something is unsaved.**

| Status | Text | People can |
|---|---|---|
| Saved | "Saved" | Leave |
| Saving | "Saving…" | Keep writing |
| Offline | "Offline. 3 changes saved on this device" | Keep writing |
| Failed | "Couldn't save. Retry" | Retry, or copy their text |
| Conflict | "Changed in another tab" | Compare and choose |

| Part | Mistake | Fix |
|---|---|---|
| Timing | One request per key | One after a pause |
| Status | "Saved" as soon as the request is sent | After the reply |
| Two tabs | The last one wins | Merge, or warn |
| Closing | A warning every time | Only with unsaved changes |

## How this fits with other topics

- For settings that save at once, see [settings-pages.md](settings-pages.md).
- For requests without a reply, see [submit-once.md](submit-once.md).

## Implementation notes

- Only waiting for a pause isn't enough: someone who types without stopping never saves. Also save at least every 10 seconds or so, and when a field loses focus.
- Save when the page is hidden, with the `visibilitychange` event. On phones it's often the last event a page gets.
- `beforeunload` shows the browser's own warning. You can't change its text, it needs people to have used the page first, and phones often skip it. So the copy on the device is the real protection. Add the listener only while something is unsaved.
- Send a version number with each save. If the server has a newer one, it refuses, and the screen shows the conflict.
- Retry by itself, with longer and longer waits. Don't trust `navigator.onLine` alone: it can say online when nothing gets through.
- Give each queued edit an ID, so sending it twice does no harm.
- Autosave needs an undo or a version history, because a mistake is saved too.
- Don't save by itself when the change has effects on others, such as publishing, sending or paying. Save a draft and keep the button.
- On a shared computer, text stored on the device can be read by others. Remove it after it's saved and when people sign out, and don't store passwords or card details.
- Announce failures and going offline, but not every "Saved".

## Checklist

- [ ] "Saved" appears only after the server confirms
- [ ] Turning off the network loses nothing, also after a reload
- [ ] Two tabs can't overwrite each other in silence
- [ ] Nonstop typing still saves
- [ ] The leave warning appears only when needed
