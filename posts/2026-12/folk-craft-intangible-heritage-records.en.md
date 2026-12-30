---
title: "Should craft heritage records capture process, tools, and master-to-apprentice teaching?"
excerpt: "The point of documenting a craft is the process, not the finished object: materials, tools, each step, and what a master explains to an apprentice. LongDrive is a pay-once archive on Arweave, so video, audio, and written records stay available for heritage programs and maker organizations."
lang: en
date: 2026-12-30
canonical_url: https://longdrive.cc/blog/folk-craft-intangible-heritage-records
---

# Should craft heritage records capture process, tools, and master-to-apprentice teaching?

A finished bowl tells you almost nothing about the 400 decisions that made it.
Museums are good at the object: dimensions, accession number, provenance, date.
They are much worse at the knowledge, because knowledge lives in hands, timing, and correction.
This article argues that a craft heritage record is only worth making if it captures process, tools, and the conversation between a master and an apprentice.
It also covers the practical side: what to film, what to record, which file formats to keep, and how to make the result outlive the hard drive it was stored on.

## Why the Process Is the Record, Not the Object

An object can be re-made by someone who still holds the knowledge; the knowledge cannot be re-made from the object.
That asymmetry is why intangible heritage gets its own category: UNESCO inscribed "Washi, craft of traditional papermaking" on the List of Intangible Cultural Heritage in Need of Urgent Safeguarding in 2014 precisely because the sheets were safe while the practice was not.
Field archives learned the same lesson early — the American Folklife Center at the Library of Congress grew out of folk song collecting that began in the late 1920s, and those collectors understood that a song is a performance, not a lyric sheet.
Craft documentation works identically. A wheel-thrown jar is a 200-second sequence of pressure decisions; photograph the jar and you have kept none of it.
Practising crafts are also shrinking fast. Trades such as hedge-laying, willow basketry, hand-forged scythes, hand-loom weaving, and traditional netting are down to small numbers of active makers in many regions, and some skills survive with fewer than two dozen practitioners worldwide.
When a master dies without a process record, the loss is not a missing artefact — it is a missing method, and methods do not come back.
There is a second reason: teaching. A master can only demonstrate one pair of hands at a time, while a recorded process becomes a second teacher that works at 2 a.m. in a workshop three countries away.
Third reason: verification. Conservators and restorers need to know how something was actually made before they can repair it responsibly.
Conservation labs at institutions such as the Victoria and Albert Museum in London and Winterthur Museum in Delaware routinely reverse-engineer historic objects, and they say the same thing every time: the making matters more than the thing.
So the test is simple. If your record would still be useful after the object is gone, you have recorded a craft; if not, you have recorded a photograph.

## What a Complete Craft Record Should Capture

Treat the record as five linked layers and capture each one separately, so a future user can pull only what they need.
**Materials.** Species, cut, grade, moisture content, supplier, and origin. For tanners: bark or leaf and the harvest month. For papermakers: kozo, gampi, or mitsumata, and whether the fibre was boiled or steamed. Weigh inputs and log them in grams.
**Tools.** Every tool gets its own entry: maker, model, age, weight, edge geometry, handle material, and who maintains it. Photograph the wear, not just the clean tool — the hollow in a plane sole or the polish on a burnisher is data.
**Steps.** Sequence, duration, temperature, humidity, tolerances, and order of operations. Log the kiln curve, the soak time, the quench medium, the number of passes, and the reduction per pass.
**Failures.** Record cracks, warps, blisters, and the repair. A master's real curriculum is roughly 80 percent error correction, and that is the part nobody writes down.
**Teaching.** The verbal layer: what the master says, what the apprentice asks, and what gets corrected mid-stroke. Capture the metaphors too ("feel it like butter, not clay"), because those are how tacit knowledge is transmitted.
Aim for 10 to 15 minutes of spoken "why" per major step, and record at least three complete cycles of the work, including one that goes wrong.
Also capture the context that usually gets dropped: the sound of a correctly tuned loom, the smoke of a firing, the music played in the shop, the price of materials, and where the raw stock is genuinely sourced today.
Finally, record the economics. What the piece sells for, how long it takes, whether the maker can earn a living — heritage programmes need those numbers to justify apprenticeship funding.
Keep the tool inventory in a plain CSV and the step log in plain text or Markdown. Proprietary documents rot; CSV and TXT do not.

## How to Film, Record, and Store the Teaching

Run two or three cameras: a locked-off wide on a tripod, a 100mm macro on the hands, and an over-shoulder camera for the master's face and gaze.
Shoot 4K (3840 × 2160) at 25 or 30 fps for the main timeline, and add a 120 fps slow-motion pass for the one moment that cannot be repeated — the pour, the strike, the pull.
Audio matters more than picture. Put a lavalier on the master, a boom overhead, and record everything to a separate recorder at 24-bit / 96 kHz WAV; a 45-minute lesson is about 1.5 GB uncompressed, which is a fair price for the clearest possible voice.
Keep peaks around −12 dBFS, record 60 seconds of room tone at the start of every session, and never let the master's explanation be the only track.
Light with two 300 W LED panels at 5600 K and CRI 95+, and match shutter to mains frequency (1/50 in 50 Hz regions) to avoid flicker on rotating wheels.
Slate verbally at the top of each take: date, craft, master's name, step number, and take number. It saves hours during logging.
Transcribe as you go. A rough transcript plus WebVTT subtitles makes the footage searchable, and a plain-text transcript is the piece most likely to be read a century from now.
Keep masters in open or archival formats — ProRes 422 HQ or FFV1 in MKV for video, WAV or FLAC for audio, TIFF for stills — and make H.264/H.265 MP4 access copies for sharing.
Attach a manifest: Dublin Core or MODS metadata for description, PREMIS for preservation events, and a SHA-256 checksum for every file so corruption is detectable rather than discovered.
Back up on the 3-2-1 rule: three copies, two different media, one off-site. LTO-8 tape (12 TB native per cartridge) is still the standard for institutional masters.
Then add a copy that does not depend on your subscription, your institution's budget line, or a link rotting on a server. LongDrive is a pay-once archive on Arweave, so video, audio, and written records are uploaded once, receive a permanent transaction ID, and stay retrievable for heritage programmes and maker organisations instead of expiring with a monthly plan.
Use a boring naming convention that survives: `craft-master-year-step-take`, for example `washi-tanabe-2025-s03-t02`.
Get consent in writing before you press record, covering public release, embargo period, and any restricted knowledge — and note community protocols where techniques are culturally sensitive.

## FAQ

**1. How long does it take to record one master properly?**
Plan three visits of four to six hours each, not one long day.
The first visit is tools and materials, the second is a full production cycle, and the third is the teaching conversation plus re-shoots.
Budget roughly 12 hours of raw footage per master, then 8 to 10 hours of logging, transcription, and checksumming.

**2. What if the maker refuses to share a technique publicly?**
Tier the record rather than discarding it. Store restricted files separately from the open set, with an embargo date and a clear note in the manifest.
Many archives use rights statements or Traditional Knowledge Labels to mark access conditions, and you can mirror that approach by keeping the public layer (materials, tools, general sequence) open while the closed layer stays private.
Ask the maker to sign a release that specifies exactly what is open, what is restricted, and who may review the restricted material.

**3. Do I need specialist archival software to keep this safe for decades?**
No, but you do need three unglamorous things: open formats, checksums, and redundancy.
A folder of MKV, WAV, TIFF, PDF/A, CSV, and TXT files with a SHA-256 list and a plain-text manifest can be read with free tools in 50 years.
What kills records is not format obscurity — it is a lapsed hosting account, a dead external drive, or a filename nobody can interpret.

## From Recording to a Permanent Archive

Work in four weeks. Week one: interview the master about their own training, write the shot list, and build the empty tool inventory CSV.
Week two: record the three sessions, capturing wide, macro, and slow-motion passes plus a separate 24-bit audio feed.
Week three: log every step with numbers, transcribe the teaching dialogue, and photograph each tool with a scale reference.
Week four: package everything — masters, access copies, transcript, tool CSV, step log, manifest, checksums, and signed releases — into one folder structure with a single README.
Then place it where it will be found. Field recordings are accepted by national and university collections, folk life centres, and DPLA-linked hubs, and a well-packaged deposit is far more likely to be accepted than a shoebox of memory cards.
Keep your own durable copy alongside the institutional deposit, because deposits can be withdrawn, migrated, or lost in a server refresh.
This is where a pay-once archive earns its place: upload the full bundle to LongDrive once, and the video, audio, and written records stay available on Arweave without renewal fees or a subscription you have to remember to pay.
For a maker organisation running apprenticeships, that means the same reference material is accessible to every apprentice for years, not just during one funded project cycle.
Measure the result honestly: can a stranger, with no access to the master, complete the first step from your record alone? If the answer is yes, you have built heritage rather than a scrapbook.
And record the next master while you still can — the archive is only as strong as the number of practitioners still willing to be filmed.

*This article is for general information only and is not legal or technical advice. Nothing here is an endorsement of any specific product or service.*


---
*Cross-posted from [Long Drive Blog](https://longdrive.cc/blog) — permanent storage on Arweave. 本文由超算国际（香港）自动发布。*
