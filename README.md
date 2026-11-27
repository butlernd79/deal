# Deal

A two-screen performance app for the ACAAN card routine. One screen for the
spectator (card, number, two buttons; tapping the card moves both values and
never counts — "New card" is the counted card control), one console for the
performer (stack, anchor, force settings, live state).

Single self-contained HTML file. No build step, no network, no accounts.

## Use

Open the page and hand it over. It opens armed with Mnemonica, 4♣ on top (so 9♦
is on the bottom) and one click to force. Nothing to set up.

If the deck has been cut, or you are using another stack: four taps in the
top-left corner, enter the card you can actually see, **Accept**, **To deck**.
That is the only setup there is.

Four quick taps in the top-left corner reopens the full console.

Mid-routine there is a faster way: four quick taps in the empty strip under the
two buttons, then scroll down a little. A small panel appears under the deck
screen holding only two things — either a green READY pill or a mini card to cut
to the bottom (tap it once you have cut), and a top/bottom picker with a card
grid. It is locked again by any press on the deck, and it is invisible until you
scroll, so the spectator never sees it by accident.

## What is built

- Any stack can be imported from a link, no typing: append `#s=AS,3S,7D,…` to
  the URL. The fragment is never sent to the server, so the order is not
  published; it is written to local storage and the fragment is then cleared
  from the address bar.
- Mnemonica, Aronson, Si Stebbins, new-deck order and the Osterlind
  Breakthrough Card System (included at the book owner's request), plus a
  validated custom stack. Paste a book's table straight in: position numbers, newlines, `8S`,
  `8♠`, `10H` all parse. Anything that is not 52 unique cards is rejected.
- Anchor from the top card, the bottom card, or any card you sight.
- The force fires only on the spectator's own press, N presses after they last
  chose freely. Which variable stays free is their last choice, or can be fixed.
- State survives lock, reload and crash. Re-arm is automatic if they go back.
- Status light at the top of the console: waiting / ready / matched, naming the
  exact control. If they stop on a non-match, the console names the card that
  must be cut to the bottom to make it land, and "I made that cut" re-anchors
  the deck to match what is now physically true.
- In-page self-test button proves the engine.

## What is not built

- Two-device pairing (needs a signalling channel, i.e. the internet).
- Service worker, so true offline use needs the page already cached.
- Number range other than 1-52.
- Notification suppression, which only a native app can do.

## Note

The source is public, so the method is readable. Fine for an owned prototype,
not for a commercial release.
