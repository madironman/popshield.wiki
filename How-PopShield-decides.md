# How PopShield decides

Most ad blockers work from long lists of known advertising addresses. PopShield takes a different approach: it asks whether **you** actually meant to open the new tab.

## The idea in one paragraph

Browsers already try to stop popups that appear out of nowhere: a page may only open a new tab right after you click. Ad scripts get around this by listening for *every* click on the page — so when you press a button, they hijack that click for themselves. PopShield watches the same click from a place the page can't reach and checks who it was really meant for. A click on a share button that opens a share window is fine. The same click being grabbed by a script that listens to the whole page, by an invisible layer stretched over the page, or by something that fires a moment later on a timer, is not.

## What gets stopped

- **Ad tabs and popups** that open when you click anywhere on a page.
- **Popunders** — ad windows that hide behind the page you're on.
- **Invisible layers** stretched over a page so that your first click lands on an ad.
- **Tab-unders** — the page you wanted opens in a new tab while your current tab is turned into an ad.
- **Redirect hijacks** — your tab is sent to another site right after you click, or taken over by content embedded from another site inside the page (PopShield sends it straight back).
- **Swapped links** — a script changes where a link goes in the split second between your press and your click. PopShield closes the ad and opens the link you actually clicked.

## What still works

Links you click, middle-click or ctrl-click; "Open link in new tab" from the right-click menu; sign-in and share buttons; downloads; and payment pages that pass you on to your bank.

## Two layers of safety

PopShield checks every attempt to open a tab before it happens. As a safety net, Chrome's own record of new tabs is checked too: any tab a page opens without a confirmed click from you is closed immediately. That way, even a trick PopShield hasn't seen before can't keep a tab open.

For the technical details, see the [architecture document](https://github.com/madironman/popshield/blob/main/docs/ARCHITECTURE.md).
