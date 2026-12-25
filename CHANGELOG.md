# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/).

## [0.20.3] - 2026-12-18

### Added

- **Events link straight to Google Maps.** Under "Auf dem Lageplan anzeigen", the "Ort" box of an
  event now has the same "In Google Maps öffnen" button as the building details on the Lageplan,
  so visitors can start navigation from the event page without going through the Lageplan. It
  passes the building's coordinates, never its name, and only appears when the building has a
  position.

## [0.20.2] - 2026-11-18

Fix found while checking the live site the day before the HIT.

### Fixed

- **The event search failed when the search term contained German quotation marks, a dash or an
  emoji.** Phone keyboards turn typed quotes into „…“, and a search like „Lehramt“ answered with an
  error instead of results (umlauts were not affected). The public events API copied the search
  term into a diagnostic response header (`X-Cache-Key`), and HTTP headers cannot carry characters
  beyond Latin-1. The header is gone from that API and from `/api/study-programs`, which had the
  same problem with its `institution` parameter; the `X-Cache: HIT/MISS` header stays.

## [0.20.1] - 2026-11-11

Fix from the ZSB's feedback.

### Fixed

- **"Auf dem Lageplan anzeigen" on an event led to the wrong place in Google Maps.** Since June the
  button sent Google the building's name together with its address ("11, Neuer Graben 29, …",
  "FC, Caprivistraße 3, …"), and Google read the building number as part of the address: the
  Schloss ended up near the Neumarkt and the FC building on the Caprivi campus. The button now
  opens the site's own Lageplan, zoomed in on the building, with the building highlighted and its
  details open; on phones the map comes first. The building's details below the map have an
  "In Google Maps öffnen" button that passes the building's coordinates, which Google cannot
  misread (as the route planner's "In Google Maps öffnen" for the whole Stundenplan already did).

## [0.20.0] - 2026-10-30

Changes to the PDF program booklet from the ZSB's feedback. The booklet is the fallback in case
the website goes down under load on the day.

### Changed

- **The booklet has a Lehramt section of its own.** The overarching Lehramt talks ("Lehrer\*in
  werden in Osnabrück: …" for each Schulform) are marked "Rund ums Studium", so the booklet listed
  them only there, and its two Lehramt Studienfelder (Universität "Lehramt", Hochschule "Lehramt an
  berufsbildenden Schulen") held only the events of the berufliche Fachrichtungen. Both Studienfelder
  are replaced by one Lehramt section after the Universität: first the events for each Schulform, as
  on the website's Lehramt page, then the events of each berufliche Fachrichtung. The overarching
  talks stay under "Rund ums Studium" as well, as on the website. The table of contents lists each
  Schulform and the Fachrichtungen with their pages.
- **The Infomärkte list their stands.** Under each Infomarkt the booklet now lists the stands there,
  as on the Infomärkte page and in the same order of markets (Schloss, SL, Caprivi). Each Infomarkt
  has its own line in the table of contents.

### Fixed

- **The booklet printed some event types in capitals** ("SCHNUPPER", "INTERAKTION", "SONSTIGES"
  instead of "Schnupperveranstaltung", "Interaktion", "Sonstiges").

## [0.19.4] - 2026-10-22

Fix from the testers' feedback.

### Fixed

- **The route planner looked like the desktop site on phones** ("Detaillierte Routenplanung" from
  the Stundenplan), and the buttons "In Google Maps öffnen" and "Stundenplan bearbeiten" could not
  be seen. A long event title in "Mein Stundenplan" stretched the page to several screen widths
  instead of being shortened with "…", so the browser zoomed out and the centred button labels
  ended up off screen. The page now keeps to the screen width.
- **The Stundenplan page was a little too wide on phones**: the "Aktualisieren" button beside
  "Empfohlene Veranstaltungen" now moves below the heading when there is no room for it.

## [0.19.3] - 2026-10-22

Security update.

**Deploy note:** the image now runs on Node.js 24 (was 20). No migration.

### Security

- **Next.js 16.2.2 → 16.4.2, with sharp 0.35.5.** Closes the critical remote-code-execution flaw in
  the image optimizer (AVIF images, GHSA-2xp9-vwfh-vxw4), the optimizer's server-side request
  forgery (GHSA-cjq9-62q9-8jv4) and the image-library flaws fixed in sharp 0.35.x. Because photo
  addresses may point to any HTTPS host, `/_next/image` fetches and decodes images for anyone who
  asks, without logging in, so these were reachable on the public site. Also includes the other
  Next.js fixes published since 16.2.2 (Server Components denial of service, middleware bypasses,
  cache poisoning).
- **Node.js 20 → 24 (LTS)** in the Docker image and CI. Node 20 reached end of life in April 2026
  and no longer receives security fixes.
- **The image optimizer's disk cache is capped at 500 MB.** By default it may grow to half the
  free disk at startup; the server has 10 GB, so requests for many different images could have
  filled it.

### Changed

- **Code adjusted to the stricter React rules that come with Next.js 16.4.** The admin lists, the
  event lists, the Stundenplan, the Lageplan and the Studiennavigator now set their loading state
  in promise callbacks or during render instead of directly inside effects. No visible change is
  intended; filtered lists now show their spinner one render earlier.

## [0.19.2] - 2026-10-08

### Fixed

- **"Fehler beim Speichern / Failed to update event" when saving certain events.** Events with a
  lecturer entry that has no affiliation (e.g. "Mitarbeitende", "N.N.", "Fachschaft") could not be
  saved from the edit page at all, whatever was changed: the form sends an empty affiliation, which
  the database rejects. An empty affiliation is now stored as "none". 22 events on the test
  instance were affected; the report concerned the photo of "Gewinne einen Einblick in das
  Musikstudium am IfM", but the photo itself was not the cause.

## [0.19.1] - 2026-10-07

Route planner fixes from the ZSB's report.

**Deploy note:** runs migration `cached_route_coordinates` (four nullable columns on
`cached_routes`). All existing cached routes are recomputed the first time they are used, which
costs one Google Directions request each (71 routes on the test instance).

### Fixed

- **The route planner led from CN to building 69 instead of the Schloss (building 11).** In early
  September building 11 briefly had coordinates at Westerberg next to building 69. Routes computed
  at that time (CN ↔ 11, 11 → SL, Physik → 11) stayed in the route cache after the coordinates were
  corrected, because cached routes were never checked against the buildings' current positions.
  Each cached route now records the positions it was computed from and is recomputed automatically
  as soon as either building has moved.
- **No route to or from building 35 ("Fachbereich Biologie").** The building lookup lowercased
  the identifier before searching, so buildings whose identifier contains capitals were found only
  by a name match, or not at all. It now looks for the exact identifier first.

## [0.19.0] - 2026-10-07

Photos and videos on events, reported by the ZSB's correction round.

**Deploy note:** runs migration `event_media` (new table `uploaded_images`, new column
`events.videoUrl`, and clears photo references to the old `/uploads/…` files, which no longer
exist). The Datenschutz page gains a section on embedded videos; the ZSB should confirm its wording.

### Added

- **Video field** on events for YouTube and Vimeo links. On the event page the video is loaded
  only after visitors click "Video abspielen" (with a short privacy notice); before that nothing is
  sent to YouTube or Vimeo. A link "Auf YouTube/Vimeo ansehen" is always offered. The CSV export
  has a new "Video-URL" column.

### Fixed

- **Uploaded photos never appeared.** The upload succeeded, but the file was written into the
  app's `public/` folder, which the production server does not serve for files added after the
  build, and every redeploy deleted it. Photos are now stored in the database and served from
  `/api/images/…`. Only real JPEG, PNG and WebP files are accepted, judged by their content.
- **Photo links that are not images** (a web page, a YouTube link) were accepted and showed as a
  broken image. The form now checks that the address really is an image, points video links to the
  video field, accepts images dragged in from another browser tab, and shows when a stored photo
  cannot be displayed. The server rejects such values with a German message, and visitors never
  see a broken image frame.
- On phones, event pages with long German compound words in the title (e.g.
  "Wirtschaftsingenieurwesen") could be scrolled sideways. Long words are now hyphenated on small
  screens.

## [0.18.0] - 2026-10-01

Feedback from the ZSB's October test round.

**Deploy note:** runs the migration `shuttle_stops` (new table, pre-filled with the three existing
stops). Building **04** currently has the coordinates -1 / 1 on the test instance (an artefact of
the bug fixed below) and should be corrected in the admin area after the deploy.

### Changed

- The **Studiennavigator** is switched off for HIT 2026: it no longer appears in the header, the
  mobile menu, the footer or on the homepage, `/navigator` answers 404 and the navigator APIs
  answer 404 without contacting the language model. The code stays in place; the switch is
  `NAVIGATOR_ENABLED` in `src/lib/features.ts`.
- Visitors are no longer pointed to the help manual: the footer's **Hilfe & Anleitung**, the "?"
  icon in the header, the **Hilfe** entry in the mobile menu and the "?" icons next to the page
  titles of Veranstaltungen, Stundenplan and Routenplanung are gone, since the ZSB's FAQs cover
  these questions. The admin area keeps its **Hilfe** entry.
- **Shuttle-bus stops** are now maintained in the admin area (Shuttle-Busse → Haltestellen) with
  6-decimal coordinates, instead of being fixed in the code with 3–4 decimals, which placed the
  Schloss stop inside the OsnabrückHalle.

### Fixed

- The coordinates of buildings without a stored position (02, 04, FB, Mensa Schlossgarten) could
  not be entered: the empty number field showed its example value like a real value that could
  not be selected, and the arrow keys turned it into -1 / 1. Coordinate fields are now text
  fields with a clearly marked example, accept the German decimal comma, split a pair copied from
  Google Maps across both fields, explain invalid input and warn when a point is not in
  Osnabrück. The server rejects invalid or half-filled coordinates with a German message instead
  of failing or storing them, and the building dialog now shows that message.
- `START_URL` and `CONTACT_EMAIL` were only read at request time on the homepage. Every other
  public page (Veranstaltungen, Stundenplan, Routenplanung, Hilfe, Impressum, …) was prerendered
  when the image was built, so the header's Start link and the footer's contact address there kept
  the build-time values after a `.env` change. Public pages are now rendered per request, so a
  change plus container restart takes effect everywhere.

## [0.17.4] - 2026-09-29

### Changed

- The **Start** entry in the header menu (desktop and mobile) now leads to the ZSB's HIT page
  (`https://www.zsb-os.de/hit`), because the programme site is embedded there. The target is
  configurable at runtime via `START_URL`; the internal homepage `/` remains reachable.

## [0.17.3] - 2026-09-24

Navigation and map fixes reported by the ZSB test round.

### Fixed

- The mobile menu was missing the **Routenplanung** entry.
- The Lageplan opened somewhere in the Alps when the Stundenplan was empty: buildings without
  stored coordinates were averaged in as 0°/0°. Buildings without a position are now excluded from
  the map centre and from the markers, and the routing APIs answer 422 instead of routing to 0/0.
- The campus dropdown above the map (Schloss, Westerberg, Caprivi) did not change the visible map
  section and, because the database spells campuses as "Innenstadt", "Westerberg", "Caprivi", it
  matched no building at all and every popup said "Sonstige". Campus values are now normalised once
  on the server (`src/lib/campus.ts`), and choosing a campus flies the map to its buildings.
- Shuttle-bus stop signs were drawn half a sign too high: the round Zeichen 224 icon was anchored at
  its bottom edge instead of its centre.
- PDF booklet: the Hochschule's "Zentrale Angebote" were merged into the Universität's section
  of the same name. Sections are now keyed by institution and name.

## [0.17.2] - 2026-09-24

### Fixed

- Studiennavigator: the "Nächste Schritte" links under the recommendations (Studienberatung,
  Studieren probieren, Tests zur Studienorientierung) and the psychological-counselling link in the
  crisis banner pointed to pages that do not exist. They now go to the verified ZSB and
  Studentenwerk pages, which cover both Universität and Hochschule.

## [0.17.1] - 2026-09-21

### Fixed

- Studiennavigator: internal catalogue IDs such as "(P76)" no longer appear in the chat text; they
  are stripped server-side and the model is told to keep them out of the visible reply.
- Studiennavigator: a revised recommendation after a follow-up question stays at five entries at
  most.

## [0.17.0] - 2026-09-21

Studiennavigator rework: the recommendations are now produced by the language model itself,
based on the programme catalogue from the database, instead of a keyword matcher. This is the
answer to the ZSB feedback that the old suggestions did not hold up against the university's
Studiengangsplaner.

### Changed

- **Studiennavigator recommendations come from the model.** The full list of Studiengänge
  (name, Universität/Hochschule, Studienfeld, Lehramt tags) is read from the database and handed
  to the model with every message, so changes made in the admin area show up in the navigator
  within ten minutes without a redeploy. The model asks four to five guided questions with
  tap-able answer options (a fixed first question on preferred kinds of activities, one on
  Lehramt with a Schulform follow-up), then names three to five Studiengänge with a one-sentence
  reason each and the matching HIT events. Afterwards the chat stays open for follow-up
  questions, and the model may revise its list.
- The recommendation cards show the model's reason instead of a percentage score; a summary
  sentence sits above the list. Programmes recommended as Lehramtsstudiengang or berufliche
  Fachrichtung add a pointer to the Kombinationsregeln on the Lehramt page.
- Answer options render as chips with a short description; free text is always possible.
- Navigator sessions are stored in Redis (two-hour lifetime) with an in-memory fallback, so a
  container restart no longer drops running conversations. Sessions are processed one message at
  a time, and a failed message leaves no trace in the conversation.
- `/api/navigator` is rate-limited per IP (20 messages and 10 new sessions per minute) and
  validates client-supplied session IDs.

### Removed

- The keyword-based programme scorer and the offline fallback question script. When the language
  model gateway is unreachable, the chat now shows "Der Studiennavigator ist gerade nicht
  erreichbar" with a link to the Studienfelder instead of made-up results.
- Google Gemini support (`GOOGLE_AI_API_KEY`, `GOOGLE_AI_MODEL`). Only OpenAI-compatible
  endpoints (`OPENAI_API_BASE_URL`, `OPENAI_API_KEY`, `OPENAI_MODEL`) remain, which is what the
  LiteLLM setup uses.

### Fixed

- Nature-related conversations no longer surface Soziale Arbeit or Fahrzeugtechnik because of
  substring matches on "arbeiten" or "Ökosysteme".
- Links in chat replies are limited to internal paths and http(s) URLs; anything else renders as
  plain text.

## [0.16.0] - 2026-07-30

Feedback round following the data-entry ("Datenerfassung") test phase: a repaired export, a real
delete workflow for organizers, correct German alphabetical sorting, admin-editable homepage
texts, and a few housekeeping fixes.

### Added

- Admin event form: a **"Bestehende Melder*in übernehmen"** picker lets admins search existing
  Melder*innen by name, e-mail or organisational unit and fill the whole Melder profile from one
  click, instead of retyping contact details for every event. **"Neue Melder*in anlegen"** resets
  the form to enter a new person by hand.
- Organizers can now delete their own Veranstaltung directly, before the Anmeldefrist — via the
  "…" menu in the events list or a new delete button on the event's edit page. After the deadline,
  only an administrator can delete it.
- Admins can edit selected homepage texts (hero heading/intro, the four statistic tiles, and the
  Universität/Hochschule cards) on a new **Texte** page (`/admin/texte`). Changes go live
  immediately; **"Auf Standard zurücksetzen"** reverts a text to its shipped default.
- The homepage now shows a **"Noch x Tage bis zum HIT"** countdown to the event date.
- Numbered pagination (page numbers + "Seite X von Y · Z Veranstaltungen") replaces the old
  Zurück/Weiter-only controls on the public `/events` list and on the admin events list; it
  collapses to a compact `‹ 1/3 ›` indicator on narrow screens.

### Changed

- Alphabetical sorting throughout the site (Studiengänge, Studienfelder, Gebäude, filter
  dropdowns, exports, and the Studiengänge A-Z index) now follows correct German (DIN 5007-1)
  ordering. Names starting with Ö, Ä, Ü now sort in their proper place instead of after Z — e.g.
  "Ökotrophologie" now appears under **O** on the A-Z page.
- The "nach Studiengang" Excel export was extended: the first sheet is now a **Gesamtliste**
  listing all events, and every per-programme sheet (and the Gesamtliste) carries a **Studienfeld**
  column.
- The Universität's student figure on the homepage was corrected from "14.000+" to "13.000+".
- The admin events list now shows the server's actual German error message if deleting an event
  fails, instead of doing nothing without explanation.
- Fixed horizontal-overflow (unwanted side-scrolling) on the public event list and in the admin
  area on narrow mobile screens.

### Fixed

- The "nach Studiengang" Excel export previously failed with a server error (HTTP 500) once there
  were enough Studiengänge to produce duplicate or overly long worksheet names; export sheet names
  are now de-duplicated and truncated to Excel's limits before use.
- Deleting an event as an organizer previously had no effect through the API, because the delete
  endpoint did not check organizer/deadline permissions the same way the edit endpoint did; the
  two now use the same authorization rule.
- Removed the "Entwickler-Hinweis" box on the login page, which printed the admin login
  credentials on screen.

[0.17.4]: https://github.com/Odrec/HIT-Website-Project/releases/tag/v0.17.4
[0.17.3]: https://github.com/Odrec/HIT-Website-Project/releases/tag/v0.17.3
[0.17.2]: https://github.com/Odrec/HIT-Website-Project/releases/tag/v0.17.2
[0.17.1]: https://github.com/Odrec/HIT-Website-Project/releases/tag/v0.17.1
[0.17.0]: https://github.com/Odrec/HIT-Website-Project/releases/tag/v0.17.0
[0.16.0]: https://github.com/Odrec/HIT-Website-Project/releases/tag/v0.16.0
