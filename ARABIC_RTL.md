# Arabic & RTL rules for AI coding tools

Drop this file into your project as `ARABIC_RTL.md` and point your agent at it from `CLAUDE.md`, `AGENTS.md` or your Cursor rules ("Follow ARABIC_RTL.md for any UI that can be shown in Arabic, Farsi or another right-to-left language.").

Written by Awab Elkhalil (awab.design) from shipping a 9-language patient website with Arabic and Farsi, and from building [rtl-primitives](https://github.com/awabadam/rtl-primitives), where every rule below is covered by tests.

---

## 1. Direction

- Set `dir` and `lang` on `<html>` from the active locale (`ar`, `fa`, `he`, `ur` → `rtl`). Never hard-code `dir="rtl"` on individual components; read it from the nearest ancestor so a language switch after load still works.
- Re-check direction when it changes after mount (a language switcher). A value read once on first render goes stale.
- Use `dir="auto"` only on fields where users type mixed scripts and the text should follow what they type. Don't turn it on by default: it moves the text away from the label side.

## 2. Layout and CSS

- Use logical properties everywhere: `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `border-start-start-radius`, `text-align: start`. Never `left`/`right`/`margin-left` for layout that must flip.
- In Tailwind, use `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, `text-start`, and the `rtl:` variant only for real exceptions.
- Flexbox and grid already follow `dir`; don't add `flex-row-reverse` to "fix" RTL.
- Mirror icons that mean direction (back/next arrows, chevrons, progress, "send"). Don't mirror icons that mean something else (play, clock, checkmark, logos, the phone icon).
- Position anything driven by a percentage (slider thumbs, progress bars) with `inset-inline-start: var(--percent)` so it lands correctly both ways.

## 3. Keyboard

- In RTL, Left and Right follow reading order: in a horizontal tab list, calendar or slot grid, ArrowLeft moves to the *next* item.
- On a slider in RTL the minimum sits on the right, ArrowLeft increases the value, and pointer position is measured from the right edge.
- Up/Down, Home/End and PageUp/PageDown don't flip.

## 4. Numbers and digits

- Accept Western (0–9), Arabic-Indic (٠–٩) and Persian (۰–۹) digits in every number, phone and code field, plus the Arabic decimal (٫) and thousands (٬) separators. Normalise to Western digits before validation and storage.
- Display numbers with `Intl.NumberFormat(locale)` so each reader sees their own numerals and currency. Use it for `aria-valuetext` too, so a screen reader says the value in the reader's language.
- Never build a number string by concatenating digits and a currency symbol by hand.

## 5. Phone numbers

- Store phone numbers as E.164 (`+905551234567`). Show them formatted in the digit system the user typed.
- Arabic-Indic digits are *Arabic Number* characters in the Unicode Bidi Algorithm, so spaces between digit groups resolve right-to-left and "٠٥٥٤ ١٧٥ ٩٩" displays as "٩٩ ١٧٥ ٠٥٥٤". `dir="ltr"` alone does not fix this. Override bidi on the input (`unicode-bidi: bidi-override` with `direction: ltr`, or `<bdo dir="ltr">` for display) and keep the field aligned to the page's start edge.
- If you format as you type, track the caret by how many digits come before it, not by string index, so inserted spaces never jump the caret. Backspace over a space deletes the digit before it.

## 6. Search

- Normalise both the query and the data before matching: strip harakat (diacritics) and tatweel (ـ), treat أ إ آ ٱ as ا, ة as ه, ى as ي, and Arabic-Indic or Persian digits as Western digits. "زراعه" must find "زِراعَة".
- Lower-case Latin text the same way, so mixed-script lists search consistently.

## 7. Dates and times

- Keep stored dates ISO Gregorian (`2026-11-18`) whatever calendar is shown. Render Hijri with `Intl.DateTimeFormat(locale, { calendar: "islamic-umalqura" })` and Solar Hijri with `"persian"`.
- Take the first day of the week from locale data, not a constant: Sunday for `ar-SA`, Saturday for `ar-EG`, Monday for `tr-TR` and `en-GB`.
- For bookings across countries: generate slots as wall-clock times in the business's IANA time zone, store them as UTC instants, and display them in the visitor's zone and locale. Skip times that don't exist on a daylight-saving change day.
- Use `Intl` for all of this; a date library is optional.

## 8. Text and fonts

- Pick an Arabic font with real weights (for example IBM Plex Sans Arabic, Noto Sans Arabic, or a licensed one) and set `lang`, so the browser chooses the right shaping. Never fake bold.
- Arabic needs more line height than Latin (start around 1.6 for body text) and should never use letter-spacing.
- Don't truncate Arabic with CSS letter limits tuned for English; Arabic strings are often shorter in characters but wider.
- Text inside images can't be translated, and screen readers and AI assistants can't read it reliably. Put prices, opening hours and contact details in real text.

## 9. Strings and accessibility

- Every built-in string ("Next month", "No results", errors) comes from a translation table with English and Arabic at minimum, chosen from the `locale` prop or the page's `lang`, and overridable.
- Spoken labels must be full sentences in the locale ("الأربعاء، ٨ جمادى الآخرة ١٤٤٨ هـ"), not raw values.
- Test in both directions: keyboard behaviour with `dir="rtl"` set on an ancestor and set after mount, an axe scan of every component, and screen-reader announcements in Arabic.

## 10. Before you say a screen is done

- [ ] Switch the page to Arabic: does anything still sit on the wrong side?
- [ ] Type a phone number in Arabic-Indic digits: does it stay in order?
- [ ] Search for a word without its diacritics: does it match?
- [ ] Use the arrow keys in every grid, tab list and slider in RTL.
- [ ] Book a slot from a different time zone: is the time right?
- [ ] Turn on a screen reader in Arabic: is every value read in Arabic numerals and full sentences?

---
Need the components, not just the rules? [rtl-primitives](https://github.com/awabadam/rtl-primitives) ships them as headless React hooks. For breadth (30+ languages, 13 calendars), use React Aria.
