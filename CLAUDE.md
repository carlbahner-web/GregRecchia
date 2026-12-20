# gregrecchiaproductions.com

Greg Recchia's one-page site, replacing his Squarespace page. Greg is Carl's student; Carl manages him (StudioLand MGMT).
Carl, 10 Nov 2026: "something more like a one pager rather than an elaborate three.js behemoth like my site", in
"Definitely his branding".

No framework, no build step. Netlify publishes `site/` (`netlify.toml`).

`main` is what Netlify publishes (https://gregrecchia.netlify.app), and all work goes straight onto it: "Yeah lets only
work on main now" (Carl, 11 Nov 2026). Every push to `main` goes live. Until it is on Netlify, Carl sees it at https://claude.ai/artifact/XA2wrXqQrUkxmvVJyUHMHd (private to him), built by
`python3 tools/build_preview.py <dir>` and published with its `img/`, `audio/` and `video/` beside it. The site's paths are
relative so the same page works there; its form only says it is a preview.

## What's in it
- `site/index.html`: the whole page, styles and script inline. Sections in his Squarespace order: hero, intro, the player,
  testimonials, contact. His five steps came off: "Yeah take em out" (Carl, 10 Nov 2026), as they repeated his intro
  (vocals, transitions, ear candy) before the songs; kept in `archive/five-steps.html` to put back.
- His branding, read off his Squarespace page (saved as a PDF, 10 Nov 2026): black and butter-cream type (still the hero's), and his three fonts, Encode Sans Condensed, Krub and Alfa Slab One, saved in `site/fonts/` (latin only).
- His name is set in Portofino Gelateria Caps (real words, not a picture) at the top, in the bar and in the footer, his
  circle-and-arcs mark kept beside it: "change the top and the footer, but keep the little icon logo thing we made" (Carl,
  11 Nov 2026), shown it beside the traced FBS Funegral. Each sized to the width the traced name had (`.wordmark`,
  `.tb-name`, `--text-name-bar`, `--text-name-foot`). So Greg needs no Funegral licence; what follows is how it was.
  The picture a shared link shows (`img/share.jpg`, `?v=2` so apps fetch it afresh) has it too since 11 Nov 2026 ("make that
  updated link preview pic", Carl): the hero's mark, name and MIXER & CO-PRODUCER over the console clip.
- More of it in the Gelateria font (Carl, 11 Nov 2026): every button ("oh and the buttons should use galeteria too"),
  the quotes' opening mark (drawn whole; the slab's was cut off in a box too short: "look cutoff or weird"), and the deck's
  HEAR FOR YOURSELF, sized each time so its last letter ends over the progress line's right end ("size it so it's
  right-aligned with the right end of the play bar", `data-idle` on the title, HEAR FOR YOURSELF ENDS WHERE THE PROGRESS
  LINE ENDS in the player). LET'S MAKE IT HAPPEN is one row across the page above the contact's words, video and form,
  shrinking to fit on a phone ("can we make "let's make it happen" one row?").
- His name in FBS Funegral, on trial: "Can we isolate this and try it?" (Carl, 10 Nov 2026, with a type sample of
  GREG RECCHIA). Traced into `img/wordmark.svg` and drawn as a CSS mask (`.wordmark`) so it takes any colour; the
  sample faded out over the A's right foot, so each column was darkened back to full ink before tracing. In the hero
  it replaces the logo's small navy name, under his mark, with
  MIXER & CO-PRODUCER spaced under it, in white: "Instead of productions, can it say MIXER & CO-PRODUCER" (Carl, 10 Nov 2026). It is a commercial font: Greg needs a licence for it as a logo if he keeps it.
- The headline, EARWORM ARCHITECT FOR / HOOK-OBSESSED INDIE ARTISTS, in the MIXER & CO-PRODUCER line's type
  (Encode Sans Condensed 600, spaced capitals), bigger: "can you use that for the architect lines? Maybe a bigger size
  though?" (Carl, 10 Nov 2026). Two lines, broken after FOR. Where the headline and buttons finally go is his to pick
  (A in the wood, B a strip along the video's foot, C the buttons top right; B recommended).
- The hero is two thirds of the screen tall, its video cropped from the bottom at the size it always had and the name and
  headline higher with it: "can we move the hero image up higher on the page? and then make the video not as tall? but
  cropping the bottom 1/3rd or so(?) not just scaling the whole thing down" (Carl, 10 Nov 2026).
- The hero's background is Greg at the console, looping silently behind the type: "Can we use one of these for the
  top of the page? Like a background video?" (Carl, 10 Nov 2026, with three clips). Of the three it is
  `Contact_Vid.mov`; in the other two he stands facing the camera in the middle of the frame, where the headline sits.
  `video/console.mp4` (H.264, no sound, 1.1 MB) with its first frame as the poster; darkened by `.hero::before`;
  held on that frame for anyone who asks for less motion. Held to its right edge, where he sits, so any narrow
  screen crops the speakers on the left and never him: "can we fix the top video so that it always has greg in frame? like,
  maybe right-align it?" (Carl, 10 Nov 2026).
- His mark, a circle with two arcs, flipped: "Can we flip this horizontally and use it to replace the old waveform
  logo?" (Carl, 10 Nov 2026). Traced into `img/mark.svg` and painted as a mask like the wordmark: white in the hero,
  cream in the footer, and the tab icon: off-white on a charcoal square (`img/favicon.svg`, `favicon-32.png`,
  `apple-touch-icon.png`, `icon-512.png`), so it shows on light and dark tab bars ("can we make his little icon the page
  favicon", Carl, 11 Nov 2026; it had been butter on nothing). The old headphone-and-waveform logo is gone from
  the site. `img/share.jpg`, the picture a shared link shows, is the hero's mark and name over the console clip.
- The body below the hero, redesigned: "can you re think the design of the main body entirely? Leave the hero section
  unchanged for the moment but show off your modern web dev chops" (Carl, 10 Nov 2026). Colours from a picture he sent
  ("What about these colors? Ignore the copy and font"): off-white page, charcoal, slate, dusty blue, ochre, all named
  at the top of THE BODY in the styles; ochre is never for words on the off-white (too light). It replaced one wood
  surface with framed panels (the wood photo and his old site's tints), which he'd come to dislike ("I don't like the
  whole page scheme"). In it: a bar at the top carrying the song: "Can the audio player stay at the top in the header? And maybe even have
  the play button visible on page load and if someone clicks it, it scrolls to the player section, then pulls the vinyl
  etc" (Carl, 10 Nov 2026). From the start, over the video, its play button, the song's cover, title and artist; past the
  video it fills in with his name and CONTACT (since the officers' round, below, from the first scroll). Its first play glides down to the record player
  (the turntable just under the bar where the whole player won't fit, a phone) and puts the first record on; after that
  it plays and pauses what's on the deck; the song's cover or title glides down without playing. It replaced a small
  player at the foot of the screen; Greg
  standing in the live room (`video/greg.mp4`, now cut from his `For_Website_4.mov`: `For_Website.mov` freezes and
  jumps four times about 5.5 s in, a second each, which was the glitch: "the video is still glitchy?", Carl, 10 Nov 2026) beside his intro; words rising into
  place as you scroll (CSS scroll-driven, no script, none for less motion; the photos no longer open in from cut edges:
  "something weird happens when scrolling", Carl, 10 Nov 2026, so they hold still and the words are in by 60% on screen); the record player from his MGMT page (below), and the phone's lock-screen controls (Media Session); the quotes as a carousel (below); the contact form in charcoal with labels that float up. The hero is untouched.
- Text sizes and colours are sets, picked by Carl on the consistency officer's quiz (10 Nov 2026): six sizes as
  `--text-*` at the top of the styles, nothing faded. Colours: the hero's white and butter, the body's own set (above).
  `python3 tools/check_consistency.py` lists anything outside them; run it before every change. The rest of the
  quiz (https://claude.ai/artifact/AM6gVs8Rb5PWBfe1Q6VbEG) saves its answers in its own database: read them with
  ArtifactData `list`, collection `answers`. The officer's notes are in `.officers/` (not in git).
- Every word is his, from the Squarespace page or sent by Carl (the bio). Nothing on the page is written for him.
- The player is the record player from his StudioLand MGMT profile page, `<vinyl-player>`: "I want to take the
  portfolio player from his profile page and migrate it to his website but with different images instead of my Slmgmt
  branded art" (Carl, 10 Nov 2026). Copied from studiolandmgmt-site `portfolio-player-kit/src/vinyl-player.js` into
  `site/vinyl/vinyl-player.js`. It now differs from the kit: three of Carl's fixes to the record's movement on
  carlbahner.com (its `src/nav.mjs`) are carried over, each marked FROM CARLBAHNER: the old record fades away on the
  deck instead of flying home, one record moves at a time (a pick mid-flight is held, not cancelled), and on a phone
  no tap flash and no hover slide ("can you look at the mechanics from the Carlbahner site repo? I fixed some quirks
  with the vinyl movement", Carl, 10 Nov 2026). The kit and his MGMT pages don't have them yet. Never put `.rise` (or
  any transform) on the player or round it: it shifts the flight layer and every record in the air is drawn off its
  path. And his deck from carlbahner.com ("The 3d buttons, the placement of words. The removal of the weird shadow?",
  then "All of it", Carl, 10 Nov 2026), GREG'S DECK at the end of the component's styles: play and stop as raised keys
  that press down while held, a raised knob on a cream progress line, the title over the artist in capitals that blur
  in once the record lands and shrink to fit, keys and words sized and moved as he set them, the record and arm 1% to
  the corner and 1.5% to the front, the whole cover on the label. Its four drawings are Greg's versions of Carl's,
  `site/vinyl/art/`, made by `tools/vinyl_art.py`, every colour Greg's ("we need to change the colors of any
  illustrations"): the deck from carlbahner's own (`assets/deck-plinth.webp` there: no thick shadow along its bottom
  and right, a thinner outline) in slate; the platter a deep slate disc with Greg's mark where the STUDIOLAND MGMT
  watermark was; the record's black and the arm's ink his charcoal, their cream his off-white, the label squares and
  the arm's yellow ochre. Nothing boils: "Oh we don't want boil for Greg" (Carl, 10 Nov 2026); the kit's boil script
  (MGMT pages) is never loaded here, and carlbahner's boiling things are not brought over. Its colours and fonts (his, not
  StudioLand's licensed ones) are set on `vinyl-player` in the styles. It replaced a waveform deck built the same day.
  Four songs whose masters and art came from that MGMT page; a song is one row in the JSON inside `<vinyl-player>`
  plus its MP3 in `site/audio/` (keep each under ~40 MB) and cover in `site/img/`.
- His officers' round, 10 Nov 2026 (https://claude.ai/artifact/PDMZagr8SRjMTXWGgeXJvS; Godzilla, Grandma, simplicity,
  clutter, delight, words and a second consistency round, their notes in `.officers/`). The plain bugs and what fell
  outside his own sets were fixed straight away: "fix those objective ones and update the quiz with just the taste ones"
  (Carl). A box of only spaces is empty (and, since the Godzilla round of 19 Dec 2026, one of only characters that draw nothing: zero-width, emoji marks, tag letters) and an email with no dot after the @ or ending .con is turned away, in the
  browser's own words; a song that didn't load loads again on play; the browser leaves the bar's room above whatever it
  scrolls to (`scroll-padding-top`); a record picked while the bar's play glides down stays on; the spam trap is hidden
  from screen readers; the covers' words in two of the six sizes (15 Encode, 13 Krub) and frames 3 and square; the deck's
  artist at most three quarters of the title (his carlbahner ratio); one blue-grey for quiet words (slate); the progress
  line's focus ring the page's. THE OFFICERS' ROUND at the end of the player's styles. Grandma got through every job.
- His answers to that round's taste questions (the same quiz, 10 Nov 2026), all built the same day: LISTEN under the
  headline plays the first song as the bar's play did, and nothing shows over the video until a song is on ("i guess if
  listen is already there then we dont need the play button on page load right?", Carl), which undoes "have the play
  button visible on page load"; the bar fills in from the first scroll, its CONTACT a plain word and no LISTEN in it, no
  scroll line, no mark on a phone, its play butter and artist white over the video; the song starts as the record lands
  (sound 3.4 s after LISTEN, was 4.5) and the next comes on by itself (`autoadvance`); his style words under each cover
  (`style` in the track list); NOW PLAYING on the playing cover; no SELECTED WORK; the player with no inside edge, lined
  up with the page; the drawings in the page's exact charcoal, ochre and off-white (`tools/vinyl_art.py`); one Name box;
  the thank-you takes the form's place ("Thanks, <first name>!" and his "I'll be in touch with you shortly."); the
  page's name "Greg Recchia // Mixer & Co-Producer" with his intro sentence for search results and "© Greg Recchia";
  his Instagram (@greg_recchia_productions, from his MGMT page) in the footer; the quote's photo 150 wide on a phone (until the photos went landscape); the
  intro's heading 22 above its words. Kept: the song in the bar while the player is on screen, Listen, no prices. One test send once it's on Netlify.
- The deck is drawn in code, not a picture: "can we replace the deck with something procedural?", then, shown three,
  "ooh i like the screws" and "i meant slate" (Carl, 10 Nov 2026). A square slate board, charcoal edge, an off-white line
  inset round it and a screw in each corner (THE DECK DRAWN IN CODE, end of the player's styles); the record, arm, keys
  and words on it moved 2.4% right so they sit in its middle ("and then it will be centered too right?"). The drawn
  plinth is gone. The quote's photo and Greg's portrait size with the window and stay beside their words down to a
  phone, and the footer is one row or one column: "things like the testimonial images and the footer text gets real
  weird as things get resized" (Carl, 10 Nov 2026).
- One pair of columns for the whole page, 5 to 7 with one gap (`--cols`, `--gap-cols`), the record player's covers and
  deck too: "so the columns still don't seem intentional" (Carl, 10 Nov 2026, of four sections each starting their
  right-hand side somewhere else). The intro's words, the deck, the quote and the form all start on one line and run to
  the page's edge, the reading text no longer stopped short by a character limit; everything stacks below 760.
- The section headings (and the thank-you's) in capitals, ready for the font Carl will set them in: "can you meak the
  header texts all caps? i'll be replacing it with that one font" (Carl, 10 Nov 2026). The words themselves are unchanged.
  That font is Portofino Gelateria Caps, Carl having bought its webfont licence ("i just bought a webfont license for this
  font", 11 Nov 2026): `fonts/PortofinoGelateria-Caps.woff2`, one weight, on the section headings and the thank-you's.
  Only the web file is on the site; the desktop .otf/.ttf from his download are not published.
- The intro's heading is "Hi, I'm Greg": "can we remove "RECCHIA" from the "hi, i'm greg recchia" line?" (Carl, 10 Nov
  2026). His portrait video plays forward then backward and round again, made into the file itself (forward, then the
  same frames reversed less the two at the turns, so nothing stutters): "the hi i'm greg video seem a bit glitchy, can
  we try making it loop/boomerang?" (Carl, 10 Nov 2026). Its first 290 frames, cropped to him, then back.
- No heading over the record player: its deck says HEAR FOR YOURSELF until a record is picked, where it said CHOOSE A
  RECORD (the player's `idle` attribute): "instead of "CHOOSE A RECORD" can we put "HEAR FOR YOURSELF" there so we don't
  need that unnecessary header?" (Carl, 10 Nov 2026).
- The quote's photo has the same offset frame behind it as Greg's portrait (both are a `.portrait`): "can we put the
  little box layer thing behind the quote photos too? like you have behind the hi i'm greg video" (Carl, 10 Nov 2026).
- The quotes are a simple carousel: "i'm gonna send two more testimonaisl with photos, so can you wire it up to be a
  simple carousel?" (Carl, 10 Nov 2026). Swipe or scroll sideways, or arrows and dots under the quote's column, which
  show once there are two; round at the ends; the arrow keys when it has focus; never moves on its own. A quote is one
  `<figure class="q split">` (the comment above them says how), its photo in `img/`.
- The covers meet the deck ink to ink at any width: the first row starts on its top edge and the last line of words
  ends on its bottom edge, the rows spread to its height and the covers shrinking when the deck gets short (`--shelf-rows`,
  INK TO INK WITH THE DECK in the player): "can we make the ink-to-ink of the left column match the ink-to-ink of the
  deck, even during resizing?" (Carl, 10 Nov 2026). Measured within 1px from 1440 to 770 wide.
- The quotes' photos are landscape, 3 to 2, each placed on its subject with `--at` (Mishaal's head near the top): "I'm
  thinking we could maybe crop the images to all be a bit landscape? The three testimonials I mean" (Carl, 10 Nov 2026).
  So a phone no longer needs a smaller photo. Three quotes, from his Squarespace page as Carl sent them (10 Nov 2026),
  word for word: Mishaal Tamer, Essence Natay (her photo her "In The Light" cover, "a better one for Essence Natay"),
  Ryan Matthew. The carousel is as tall as its longest quote whichever is showing, so the section holds still: "can we
  keep a consistent section height for hte testimonials? it drifts a bit when cycling through them" (Carl, 11 Nov 2026).
  Essence's is trimmed with "…" to the same length as the others, her own words only (the RnB-to-gospel sentence and
  the one about her voice left out): "Can we trim essence's quote to be the same number of lines as the others?" (Carl,
  11 Nov 2026). Her whole quote is in git history (10 Nov 2026).
- The quotes sit on Greg's white brick wall, the whole section covered: "can we make this the background behind the
  testimonials section? and convert it to a faster loading file please" (Carl, 11 Nov 2026). Then his lighter grey
  version, `greg bricks desat light.png`: "actually use this" (the same day, after a grey one). Its dark right edge cropped
  off, it is `img/bricks.webp` (1920 wide, 37 KB) and `img/bricks-960.webp` for phones (13 KB). Its top fades up into the
  page's off-white over 90 to 200 ("can we have the very top of the brick image fade up into the background of the
  previous section?", Carl, 11 Nov 2026).
- Beside "Hi, I'm Greg" is his photo against the white brick (`img/greg-portrait.webp`), and his live-room video moved
  under the contact section's words, in the same offset frame: "Could it be used in the hi in Greg section and then move
  that video down to the contact section?" (Carl, 10 Nov 2026).
- On a phone the contact video sits under the form, not before it: "I just want to move the video to be below the contact
  form on phone" (Carl, 11 Nov 2026). The laptop keeps it under the words, beside the form.
- On a phone the covers under the deck are two rows of two, each half the width: "Can we do two rows of two vinyl on
  mobile?" (Carl, 11 Nov 2026).
- The slip mat darker, #26363f (was #364e5b), and the centre post bigger with a ring of 3: "Can you make the slip mat
  darker and the center post circle a bit thicker?" (Carl, 11 Nov 2026).
- The record is neutral black (#222 at its middle tone), its rings neutral grey: "Yeah neutral black record" (Carl, 11 Nov
  2026), asked whether it should be the page's charcoal, which leans blue-green. The one colour outside his set, on purpose
  (`tools/vinyl_art.py`, A NEUTRAL BLACK RECORD).
- Every framed picture (Greg's photo, the quotes' photos, the contact video) has two offset frames, one down and right and
  one equal and opposite, up and left: "The box behind him that's diagonally southeast of him... can we add another that is
  equal and opposite? Northwest" (Carl, 11 Nov 2026). The pictures sit 22 in from every side to leave them room.
  A picture and its two frames are one unit: on a phone Greg's photo and video are centred, the unit inside the page's
  edges ("make both of Greg's centered on phone? They're left aligned and it looks weird", Carl, 11 Nov 2026).
- Each video plays while it's on screen and pauses off it; one coming into view for the first time goes back to its first
  frame (its poster) and plays from there. The one by the contact form had played from page open, off screen, and jumped
  as it came in: "The video by the contact form" (Carl, 10 Nov 2026, of the glitch he saw "right on load"). Both keep
  `autoplay`: without it the contact video never loaded on his phone ("Now it's not loading").
- His domain, gregrecchiaproductions.com (registered at Squarespace), points at Netlify since 11 Nov 2026: in Squarespace's
  DNS the "Squarespace Defaults" were deleted and an A record `@` to `75.2.60.5` and a CNAME `www` to
  `gregrecchia.netlify.app` added; his "Squarespace Email Forwarding" records (Mailgun MX and TXT) stay untouched. The
  domain renews on its own at Squarespace, apart from the website plan. The shared-link picture, `og:url` and canonical
  use the full address.
- His bio, after the contact form and before the footer: "i want to add a bio section at the bottom after the contact
  form", then the words and "the studio photo" (Carl, 11 Nov 2026). Carl's five paragraphs word for word (his "..." as
  "…"), the first in the intro's larger type; beside it Greg at the console with the lava lamp (`img/greg-studio.webp`,
  landscape 3:2, the two frames), on the off-white page, in the page's two columns. Its heading ABOUT GREG (Carl, 11
  Nov 2026). On a laptop its words stand 64 in from the panel's edge, as from its top ("see how the bio text is too close
  on the left?"). The contact form steps in by the same amount, so its boxes and Submit start on the bio's line ("can we
  move the contact form to the right so it's in alignment with the bio section?", Carl, 11 Nov 2026).
  On a laptop it locks into the contact section, from Carl's Photoshop mockup ("is something like this crazy?", 11 Nov
  2026): its off-white climbs into the charcoal on the right, 96 under the form, the charcoal carrying on down the left
  round the video, the studio photo starting below it (`--rise`, measured by the script; THE BIO LOCKS INTO THE CONTACT
  SECTION). A phone stacks them as before. Round the cut one gap, 64: Submit to the panel, the panel to its words, the video's frame
  to the charcoal's end, that to the studio photo ("yeah do it", Carl, 11 Nov 2026). The photo is landscape, whole, its
  top 64 under the charcoal: "can we make the bottom photo landscape since we have more space to fill and that photo is
  landscape anyway" (the same day; it had been cropped tall to reach the bio's last line). Then, from his second rough markup
  ("show the image under the top section, then the main bio starting on the left and word wraping under the image"):
  ABOUT GREG and the first paragraph sit in the risen panel (`.bio-lead`); 64 under the charcoal (or the lead) the rest
  starts at the page's left edge and wraps round the landscape photo on the right, the last paragraph full width under it
  (`.bio-body`, the photo floated). A phone: heading, first paragraph, photo, the rest. No word alone on a paragraph's
  last line anywhere on the page (`text-wrap: pretty`), and the lead's own margin gone so 64 is 64: "the padding is a bit
  weird, maybe it's because there's one word on that last line?" (Carl, 11 Nov 2026). The whole line where the charcoal and the off-white meet (along under the form, round, down beside the
  video, round, along under it) is one smooth curve with rounded corners, wandering about 1px (halved from 2 on Carl's "1/2 the amplitude") in slow uneven waves like his
  mark and the Gelateria letters, drawn by the script to the page's size (`#bio-edge`; THE EDGE, ONE RIPPLING LINE): rounded
  picked over square and diagonal, then "can you give a little bit of uneven ripple to the rounded lcorners? just subtle",
  then "it still has too many elbows" and "it should happen on the entirety of the line not just the corners" (Carl, 11
  Nov 2026).
- Every hard section edge ripples like the bio's panel, about 1px in slow uneven waves, each its own: the intro under the
  video, the contact under the bricks (or the bio on a phone), the footer under the bio, and on a phone the bio under the
  bricks (EVERY HARD SECTION EDGE RIPPLES; a strip in the lower section's colour drawn by the script). "Can we do the
  ripple on all the section birders? Not necessarily making them angled, I just mean the subtle ripple" (Carl, 11 Nov
  2026). The bricks' top fades instead. The record deck's charcoal outline ripples the same way, corners square ("Add it to the record
  deck outline too please", Carl, 11 Nov 2026): the board cut to the line and the line drawn along it (THE DECK'S OUTLINE
  RIPPLES, `_rippleDeck` in the player).
- The officers' second round, 11 Nov 2026 (on the live site; notes in `.officers/*/round-2026-11-11.md`). Fixed straight
  away, as plain bugs or breaks from Carl's own picks: the bio's rise measured by layout (not mid-animation) and again
  whenever the form or thank-you changes size, so a message box dragged taller no longer slides Submit under the panel
  and the gap under Submit is 64 from the start; .CON and its cousins caught in capitals; the quotes jump for anyone who
  asks for less motion; the thank-you heading in Gelateria (a later rule had undone it); the not-found page named "Greg
  Recchia // Mixer & Co-Producer"; the bar's name read out as "Greg Recchia, back to the top" and the song by its own
  words; SUBMIT's arrow drawn (Gelateria has none); every button 16 on a phone, SUBMIT too.
  His answers to its taste questions (https://claude.ai/artifact/PfFxcgbM2wxBPnRsUNUs2z, 11 Nov 2026), all built: on a phone
  ABOUT GREG comes before the form ("Do it on phone"; the laptop keeps his mockup) and CONTACT lands on the heading so
  Submit is on screen; a phone on its side draws the deck small enough to fit, the covers no longer ink to ink there; a
  CONTACT button after the bio on a laptop; a play button with the cover and title under Mishaal Tamer's and Essence
  Natay's quotes, playing their song where they're read (THEIR SONG FROM THEIR QUOTE); a mistyped email told "Double-check
  your email so I can get back to you."; one gap under the contact heading (a later margin had doubled it); the bio at
  1.55 line spacing; the quotes' arrows and dots square. Kept: the song's name on the deck in Encode, not Gelateria.
  Asked "do we need more contact CTA buttons throughout?": the bar's CONTACT is on screen everywhere after the top.
- Contact goes to Netlify Forms (form name `contact`). Set the email it notifies in Netlify's form settings. Form detection on since 11 Nov 2026;
  the one agreed TEST message was sent then (name TEST, test@example.com), Netlify answered 200 and the page showed
  "Thanks, TEST!". Nothing more is sent for real.

## Waiting on Greg
- The other five songs from his Squarespace player: Naskar (Mishaal Tamer), Just Chill, Daylight (Ryan Pol…),
  Small Talk (JUST …), To My Grave (iiswe…). Their names were cut off in the PDF.
