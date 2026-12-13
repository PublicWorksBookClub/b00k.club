# Changelog

## Next

# 1.13.11 (2026-12-13)

- Update with today's meeting minutes

# 1.13.10 (2026-12-07)

- Add yesterday's meeting notes
- Delete stale "attachments" directory in content/minutes
- Make thumbnails of previous PDF's and update their meeting notes

# 1.13.9 (2026-11-29)

- Fix ordering of _Parmenides_ and _Dialogues of the Dead_

# 1.13.8 (2026-11-29)

- Add last few week's minutes from missed meetings
- Add Lucian and _Dialogues of the Dead_
- Add today's meeting minutes

## 1.13.7 (2026-11-26)

- Break up lessons into sub-decks so the file size is tractable

## 1.13.6 (2026-11-26)

- Add all lessons + fix minor issues with paradigms

## 1.13.5 (2026-11-25)

- Add test run of ancient greek paradigms under /flashcards

## 1.13.4 (2026-11-08)

- Update with last week's minutes (we had no meeting) and this week's
- Update Statesman conspectus together

## 1.13.2 (2026-10-27)

- Complete the index of Ovid's _Metamorphoses_ for the whole poem (checked against Soucy's translation and glossary), splitting namesakes and adding the missing vocabulary entries
- Fix vocabulary links that pointed at the wrong thing (e.g. Venus, Mars and Neptune linked the planets)
- Add epithets and transformations for Books 7–15 of _Metamorphoses_, hidden until the club reaches them, and show Books 4–5
- Add Rescue, Gift and Nature to the causes of metamorphosis
- Add family trees for Books 4–15 of _Metamorphoses_
- Fix index links on work pages for terms with spaces or punctuation, and vocabulary lookups for terms with an apostrophe

## 1.13.1 (2026-10-27)

- Update with last week's minutes
- Add _Parmenides_ to works
- Add new arc for minor works club to coincide with the next tetralogy in Thrasyllus' canon
- Update indices of Platonic works

## 1.13.0 (2026-10-23)

- Add Anki-like card capabilities + some Ancient Greek study decks

## 1.12.12 (2026-10-18)

- Update with today's minutes

## 1.12.11 (2026-10-17)

- Fix mismatched top/bottom inset background colors in iOS
- Update with missed 2026/10/11 meeting

## 1.12.10 (2026-10-04)

- Update with today's meeting

## 1.12.9 (2026-09-27)

- Update with more epithets and transformations from Ovid
- Add a "show" column to toggle at the data layer an individual row
- Add meeting minutes for canceled due to illness

## 1.12.8 (2026-09-21)

- Add latest meeting notes
- Add latest tree from Statesman taxonomy
- Add disclaimer to Ovid genealogy commentary

## 1.12.7 (2026-09-14)

- Make corrections to family tree commentary from Ovid
- Change some nav to be explicit rather than use "../" since it breaks if the path doesn't have a trailing slash

## 1.12.6 (2026-09-13)

- Change words in geometric ornament commentary
- Add dialogue shortcode
- Add family tree shortcode
- Add commentary with family trees from Ovid's _Metamorphoses_
- Add meeting notes for the week

## 1.12.5 (2026-09-07)

- Add commentary on geometric ornmanet and t4zh1b library

## 1.12.4 (2026-09-06)

- Update with today's meeting notes
- Add a "Meetings" section to each conspectus, listing the meetings that read or mentioned the work
- Fix misspelled links to Plato's _Statesman_ in the 2026-08-30 minutes

## 1.12.3 (2026-09-03)

- Update Sophist reading status
- Add Book 3 epithets from Ovid
- Add table of causes of metamorphoses
- Add table of metamorphoses
- Update tree shortcode to make edge length dynamic when there's a long edge label

## 1.12.2 (2026-08-30)

- Update with today's meeting notes
- Add Plato's _Statesman_ to readings
- Add running commentary on Plato's _Statesman_, regarding the taxonomy the visitor derives
- Update titles for /create for minutes and conspectuses

## 1.12.1 (2026-08-25)

- Remove commentary for Metamorphoses conspectus (they were migrated to their own commentary pages)
- Update titles for each of the site sections
- Fix embedded map to work with site's CSP

## 1.12.0 (2026-08-25)

- Add simple map "tour" feature to embedded map viewer
- Move Metamorphoses stuff out of conspectus and into individual commentaries (kinds and table of epithets)
- Move Argonautica stuff out of conspectus and into individual commentaries (map and catalogue of names)

## 1.11.2 (2026-08-24)

- Add a tree shortcode + macro for the general representation of trees as SVGs
- Add commentaries for Thrasyllus' tetralogies and Diogenes' taxonomy of Platonic dialogues
- Add epithets table for Ovid's _Metamorphoses_

## 1.11.1 (2026-08-23)

- Update with today's meeting notes

## 1.11.0 (2026-08-17)

- Update 2026-08-16 minutes with reading for next week + optional epigram
- Enable slugification of taxonomies
- Add [Magna I](/arcs/magna-I) arc
- Add `/works/create/`, a form for writing up a work the club is picking up, reachable from a "New conspectus" button on the readings page
- Update `/minutes/create/`, to make it easier to calculate progress of a work
- Add an `[extra.length]` option to a conspectus, e.g. tracking book progress during a burndown
- Update `justif` dependency, which was breaking on some drop caps

## 1.10.2 (2026-08-16)

- Update with meeting notes
- Update Callimachus' hymns and epigrams with abstracts
- Remove burndown for _Hekale_, since there's only one data point

## 1.10.1 (2026-08-09)

- Update with meeting notes
- Add Callimachus' Epigrams and Hymns + next reading
- Update Hekale metadata

## 1.10.0 (2026-08-09)

- Add `/minutes/create/`, a form for writing up a meeting as it happens, reachable from a "New meeting" button on the minutes page
- Remove the hairline of page background showing under the footer, left by Pagefind's screen-reader regions hanging past the end of the page

## 1.9.1 (2026-08-09)

- Fix typo in date from last week.

## 1.9.0 (2026-08-07)

- Add script to sort tables
- Add macro to visualize references to/by other works
- Add missing taxonomical entries for each work's reference to others
- Add missing taxonomical entries for each work's index

## 1.8.6 (2026-08-05)

- Add `/maps/viewer/`, a fast reader for the Argonautica map: it loads in under half a second instead of pulling down a 20 MB project file and a 46 MB editor
- Add `pnpm map:export`, which renders a `.map` project into raster tiles plus a vector overlay (see `tools/map-export/README.md`) — the generator at `/maps/interactive/` stays the way the map is edited
- Point the Argonautica's "Interactive Map" link at the new viewer, and add a separate "Edit the map" link to the generator
- Centre the emoji inside map markers again, and restore the coordinate labels, both lost when the map was lifted out of the generator

## 1.8.5 (2026-08-03)
- Add minutes from 2026-08-02 meeting
- Update Theocritus' Idylls' abstract + metadata

## 1.8.4 (2026-07-28)

- Add Theocritus' Idylls to readings
- Add Metamorphoses III arc
- Add [justif](https://github.com/lyallcooper/justif) to display justified text in a way that's closer to actual typesetting
- Scale burndown svg with whichever is bigger of estimated vs actual (but when the book is completed always scale to the completion date)

## 1.8.3 (2026-07-26)

- Update with minutes from today's meeting where we discussed Nolan's _The Odyssey_ and finished Lucretius

## 1.8.2 (2026-07-19)

- Update with minutes from today's meeting regarding Plato's Sophist and Lucretius

## 1.8.1 (2026-07-15)

- Make tags in conspectus template look more like hashtags
- Replace fuse search for pagefind

## 1.8.0 (2026-07-14)

- Add a background gradient for iphone top/bottom insets
- Add search
- Remove updates as that's basically what minutes has replaced
- Add more headings to home page, so one doesn't have to scroll to the footer to navigate

## 1.7.2 (2026-07-13)

- Set underline offset for footer links
- Improve headers for burndown charts
- Add Cratylus minutes
- Add Arrian minutes going back to Cratylus

## 1.7.1 (2026-07-12)

- Update minutes with today's meeting

## 1.7.0 (2026-07-12)

- Add "burndown" macro for showing the pace a text was read
- Add minutes section and backfill part of 2026

## 1.6.2 (2026-06-29)

- Migrate comments to a submodule and separate github repo

## 1.6.1 (2026-06-29)

- Update look for r3ply integration
- Add a footer to the base template

## 1.6.0 (2026-06-29)

- Integrate PWBC site with r3ply comments

## 1.5.14 (2026-06-08)

- Add Sophist
- Fix tags taxonomy in conspectus template
- Update word count for Theaetetus
- Add Roman Republic as a period

## 1.5.13 (2026-05-23)

- Add start and end dates for all Major/Minor Works™️ readings
- Add a "reverse" parameter to works listing macro
- Add "Quoted Works" to conspectus (for works that make extensive literal quotation of other works, e.g. Lives and Opinions of Eminent Philosophers)
- Change works macro for listing taxonomy terms to accept a list of terms rather than a page
- Remove letters of Epicurus as independent works and add "Life of Epicurus" by Diogenes Laërtius
- Add Epicurus, Euclid, Apollonius, Diogenes Laërtius to authors file
- Remove underline from "Period" column in works macro

## 1.5.12 (2026-04-22)

- Add Epicurus' Principle Doctrines to readings
- Add Epicurus' Letter to Menoeceus to readings
- Add Euclid's Elements to readings
- Update Argonautica's abstract and conspectus tags
- Sandbox hosted interactive map's more liberal CSP's

## 1.5.11 (2026-04-02)

- Host the azgaar map to avoid iframe and cross origin issues
- Update argonautica map with more birthplaces

## 1.5.10 (2026-04-01)

- Add etiology as a genre
- Add citations to the Argonautica map
- Add a "presentation mode" saved layer to the Argonautica map

## 1.5.9 (2026-03-31)

- Add instructions on how to submit edits to the Argonautica map
- Add Greek cultures to Argonautica map
- Edit Argonautica map to have large labels on two lines and distinguish places and peoples with different fonts and colors
- Finish Book I of Argonautica map

## 1.5.8 (2026-03-30)

- Update Theaetetus notes
- Update argonautica map

## 1.5.7 (2026-03-29)

- Add embedded azgaar map to Argonautica conspectus

## 1.5.6 (2026-03-28)

- Update "Theaetetus" outline
- Edit css to colorize endnote links (pink)
- Add `details` shortcode for displaying details elements and summaries
- Update to tailwind 4.2.x
- Add an Azgaar fantasy map of the Mediterranean basin
- Add PastVu to resources pages
- Add David Rumsey Map Collection to resources page
- Add "Mnamon" to resources page
- Add AWMC, Pleides, and the "myth files" to resources page

## 1.5.5 (2026-03-22)

- Update conspectus info for Cratylus
- Fix typos and tweak templates
- Begin adding Theaetetus info

## 1.5.4 (2026-02-23)

- Catalogue of names for Argonautica
- Shortcode for reading CSV's and producing tables
- Add NewComputerModern10 as a font (for article font, especially when Greek glyphs are needed)
- Fix broken link on conspectus to wikidata/wikipedia pages

## 1.5.3 (2026-02-22)

- Add more revisions to taxonomy

## 1.5.2 (2026-01-10)

- Add _Cratylus_
- Add 'currently reading' field and display it in work listing macro

## 1.5.1 (2026-01-09)

- Corrections to bibliography
- Add junicode and source serif 4 fonts
- Update social preview banner

## 1.5.0 (2026-01-08)

- Add _Anabasis_ (Arrian)
- PWBC bibliography
- Site taxonomy
- Add macros for displaying readings
- Add reference to historical thesaurus of english

## 1.4.4 (2025-12-13)

- Add _Life of Alexander_ and _Phaedo_

## 1.4.3 (2025-09-19)

- Remove .vscode/spellright.dict from source control
- Fix missing alternate title for Demosthenes' _First Philippic_

## 1.4.2 (2025-09-15)

- Add Demosthenes' _On the Crown_ and Plato's _Crito_

## 1.4.1 (2025-08-19)

- Add link to library of esoterica in the Netherlands
- Add Demosthenes' _First Philippic_ and Plato's _Apology_

## 1.4.0 (2025-08-18)

- Upgrade the site to tailwind v4

## 1.3.2 (2025-08-15)

- Make landing header bigger and show site text (but only on devices larger than mobile)
- Add formatter
- Add recent works read by the club, and update Characters to selections
- Update arc names (Anabasis III -> Nostoi I, and anabasis 4 -> Anabasis III)
- Change page template to create a title link to the present page
- Minor changes to CSS organization
- Add a "scroll ->" hint on the home page
- Add more resources: podcasts (ancient greece declassified, the hellenistic age), a stock footage category (with FedFlix), simple description of what the page is for, and a table of contents with emoji for each item
- Update serve npm script to not give 0.0.0.0 address because it was breaking document fragment links

## 1.3.1 (2025-07-24)

- Add works read since Homer
- Refactor list of works to a table
- Add 'Year' and 'Arc' columns to table (tracking club history)
- Add a notes column and style table
- Add asterisk to indicate works that were read in selection
- Add UPenn online books page to resources
- Update font styling for columns
- Force centering for order column

## 1.2.3 (2025-01-03)

- Update public domain year

## 1.2.2 (2024-12-07)

- Remove remaining reference to old URL
- Add ClassicistORG YouTube channel, for excellent videos and playlists on Classical Architecture
- Update readings with Plato's _Republic_, Euripedes' _Herakles_, and Homer's _Odyssey_

## 1.2.1 (2024-01-31)

- Update site's GitHub
- Remove link to minutes
- Set "foundations of antiquity" in draft mode
- Add "Hellenica" to works read
- Add "Antigone Journal" to /resources

## 1.2.0 (2024-01-30)

- Change site URL to https://b00k.club (from https://r33d.org)

## 1.1.1 (2023-10-26)

- Add "artvee" to resources section under tools heading

## 1.1.0 (2023-10-21)

- Update wording in README around `build-deploy` command to be more clear when it's used
- Add 'Updates' section in README, to specify how updates must be made
- Change 'YouTube Channels' heading under Resources section to 'Video Channels'
- Change 'blog' heading in 'Resources' section to 'Secondary/Editorialized Content'
- Add Loeb Classical Library to 'Reference Material' section
- Add Center for Hellenic Studies to 'Reference Material' and 'Video Channels' sections
- Add Xenophon Group International to 'Secondary/Editorialized Content'

## 1.0.14 (2023-08-13)

- Add "acoup" blog to the resources section

## 1.0.13 (2023-08-10)

- close meetings to public (for now)

## 1.0.12 (2023-08-06)

- cancel upcoming meeting

## 1.0.11 (2023-07-30)

- add Astarte Resources to the references section
- update "next meeting" section with the next meeting details

## 1.0.10 (2023-07-24)

- add Stanford Encyclopedia of Philosophy and "Thersites the Historian" (YT channel) to References section
- update "next meeting" section with the next meeting details

## 1.0.9 (2023-07-09)

- update "next meeting" section with the next meeting details

## 1.0.8 (2023-07-02)

- update "next meeting" section with reading material we'll be covering next week, along with an updated link
- add link to site's GitHub

## 1.0.7 (2023-07-01)

- update landing page with "next meeting" section, including a link to the video call, time, and what information we'll be covering in the meeting

## 1.0.6 (2023-06-19)

- update landing page with contact information to make it more clear how to join the club
- update `build-deploy` run script to not use cf env variable

## 1.0.5 (2023-05-24)

- add 'Foundations of Antiquity' as first 'public sector', along with some preliminary content
- add 'public sectors' section to landing page

## 1.0.4 (2023-05-17)

-add a 'resources' section to landing, along with a separate page

## 1.0.3 (2023-05-17)

- add `build-deploy` run script in package.json
- add 'meeting minutes' section

## 1.0.2 (2023-05-16)

- add _Zhuangzi_ [COMPLETED READING]
- fix typos in headers file

## 1.0.1 (2023-05-09)

- add _federalist papers_ [COMPLETED READING]
- add more context to README

## 1.0.0 (2023-04-03)

- prototype basic look and feel of site
- add prior works read (i.e. _Meditations_, _The Tempest_, _Antigone_, _The Book of the Thousand Nights and a Night_) [COMPLETED READING]
- establish Content Security Policy headers
