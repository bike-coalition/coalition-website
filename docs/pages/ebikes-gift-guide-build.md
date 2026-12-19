# E-Bikes page: holiday gift guide section (December 2026)

A new section on `/e-bikes`, right under the "E-Bikes: Buying Guide & Road Rules" banner, that points to the Bike Coalition x Upway E-Bike Holiday Gift Guide (a two-page PDF staff made). Nothing else on the page changed.

| Piece | Where |
| --- | --- |
| Markup (one Code block, `block-yui_3_17_2_1_1797638738373_2344`) | [src/blocks/ebikes/gift-guide.html](../../src/blocks/ebikes/gift-guide.html) |
| Styles | [gift-guide.css](../../src/blocks/ebikes/gift-guide.css) |
| Cover image (page one of the PDF, 800 x 1035) | [img/gift-guide-cover.jpg](../../src/blocks/ebikes/img/gift-guide-cover.jpg) |
| The PDF | Squarespace file storage: `/s/ebike-holiday-gift-guide.pdf` (staff's "Bike Coalition x Upway E-Bike Holiday Gift Guide FINAL.pdf") |

What it shows: an eyebrow ("Holiday gift guide · with Upway"), the headline "Not all e-bikes are the same", staff's lead paragraph, a line on what each page covers, and a Spring Green "Read the guide" button. The guide's cover sits beside the words, tilted like a printed page. The cover and the button both open the PDF. Under 760 px it stacks: words, cover, then the button at full width.

Staff's own draft of this section had uneven spacing; the build replaces it with one centered two-column grid. Staff asked for "a link for the Upway buying guide" and then to upload the guide to Squarespace and use that URL, so the guide PDF is that link.

## v0.20.0 and v0.20.1 (December 18, 2026)

- The PDF was uploaded through the link dialog's File option (a temporary text block, removed before saving). It serves as `application/pdf`.
- v0.20.0: the block. v0.20.1: the new section's own background set to Teal Green, so the banner's curve above it no longer shows the section's default lime.
- Old content: nothing was replaced; the section was added above "Thinking of buying an e-bike?".
- Live December 18, 2026: the page's Code block matches the repo file exactly. Checked at 1440 px (words beside the cover) and 390 px (stacked, button 52 px tall, nothing scrolls sideways). Both links open the PDF.

## Section below renamed (December 18, 2026)

At staff's request, the native text block in the next section (`fe-block-6b606e5b465bda3d8a25`) now reads "Three questions before you buy" (was "Thinking of buying an e-bike?"), and its subhead "Not all e-bikes are the same." is gone, since the guide section above now opens with that line. The heading keeps its Heading 1 style. Old text saved in [docs/baseline/ebikes-intro-text-2026-12-18.html](../baseline/ebikes-intro-text-2026-12-18.html). Edited in the Squarespace editor (a native block, not custom code). Checked live: the line appears once on the page; the heading sits on one line at 1440 px, 23 px above the three questions, and wraps cleanly at 390 px with nothing scrolling sideways.
