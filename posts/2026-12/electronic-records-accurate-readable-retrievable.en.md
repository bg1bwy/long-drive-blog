---
title: "Electronic Records: What Makes Them Accurate, Readable, and Retrievable?"
excerpt: "Hong Kong's electronic-record test (Cap. 553 s.8) in plain terms — accessible, accurate, provenance — and where verifiable integrity helps prove accuracy."
lang: en
date: 2026-12-20
canonical_url: https://longdrive.cc/blog/electronic-records-accurate-readable-retrievable
---

### 1. The question is not "is it electronic" but "does it meet the standard"

Section 9 of the Electronic Transactions Ordinance (Cap. 553) says an electronic record **shall not be denied admissibility in evidence in any legal proceeding on the sole ground that it is an electronic record**. That removes one obstacle — but it does not mean any electronic file counts. For a record to *satisfy a retention requirement*, it still has to clear a specific test.

### 2. The statutory test (Cap. 553, section 8)

Where a rule of law requires information to be retained, whether in writing or otherwise, retaining an electronic record satisfies that requirement only if:

> **(a)** the information contained in the electronic record remains **accessible so as to be usable for subsequent reference**;
>
> **(b)** the record is retained **in the format in which it was originally generated, sent or received, or in a format which can be demonstrated to represent accurately** the information originally generated, sent or received; and
>
> **(c)** the information which enables the **identification of the origin and destination** of the record and the **date and time** when it was sent or received is retained.

Map those three limbs to the three words people actually use:

- **Readable / retrievable** → limb (a). The record must stay accessible and usable, not merely stored. A format nobody can open, or a system that has since gone dark, fails this.
- **Accurate** → limb (b). You must be able to *demonstrate* that what you hold represents the original accurately. This is the hardest limb, because it is about proof, not storage.
- **Provenance** → limb (c). Origin, destination, date and time must be retained. "Who sent it, to whom, and when" is part of the record, not metadata you can discard.

### 3. It is a functional standard, not a prescribed method

Hong Kong's test asks whether the record **can be demonstrated to represent the original accurately** — it does not prescribe a particular system, and there is no official list of approved retention platforms. That flexibility is useful: it means a well-designed integrity mechanism can satisfy limb (b). It also means the burden is on *you* to demonstrate accuracy, because no authority has certified your storage for you.

### 4. Where integrity technology actually helps

Limb (b) — "can be demonstrated to represent accurately" — is exactly where verifiable integrity changes the answer. When a file is **anchored** — its **hash** recorded at a point in time, and later **verified** against that record — you can demonstrate that the copy you hold is bit-for-bit the one that was anchored, and that it existed at a given time. That is evidence for limb (b), and for limb (c)'s date-and-time element.

But be precise about what this proves and what it does not:

- It **can** show the file has not been altered since anchoring, and when it was anchored.
- It **cannot** prove the file was authentic *before* it was uploaded. That burden stays with you; no storage technology removes it.
- It **cannot** replace a paper original where the law requires one (see section 5).

The best candidates are **non-regenerable materials**: contracts, signed resolutions, board minutes, chat records, email screenshots. If a document can be rebuilt from another source, anchoring adds little. If it cannot, anchoring is what lets you prove it was neither altered nor lost.

### 5. What cannot simply be made electronic

Schedule 1 to Cap. 553 excludes certain matters from the electronic-record regime altogether — including wills and other testamentary documents, the creation or execution of trusts, powers of attorney, oaths, affidavits and statutory declarations, judgments and orders of court, and negotiable instruments (with limited exceptions). For those, an electronic copy can *support* the record but cannot *replace* it. If your retention obligation touches one of these, check the Ordinance's scope before assuming a digital archive is enough.

### Disclaimer

This article is general information, not legal advice, and not promotion of any service. The application of the law depends on the facts of each case and may change with amendment. Statutory references are to primary sources such as the Hong Kong e-Legislation database as at the date of writing; readers should verify against the current version. If you face an actual record-keeping or evidence question, **consult a qualified lawyer**.

### Primary sources (verify against the original)

- Electronic Transactions Ordinance (Cap. 553), ss. 8, 9 and Schedule 1 — www.elegislation.gov.hk
- Companies Ordinance (Cap. 622), ss. 373, 374 — www.elegislation.gov.hk

### About Long Drive

Long Drive (longdrive.cc) is built on the Arweave network: files are stored on a decentralised network for a one-off fee, retained long term, with optional client-side encryption before upload. It is suited to **anchoring the integrity of non-regenerable files** — generating a hash, recording a time, and verifying later — without depending on any operating company still existing.

For the full picture of how long each kind of record must actually be kept, see **[How Long Must Business Records Be Kept? Retention Periods and Penalties Across Jurisdictions](/en/blog/business-records-retention-periods-penalties)** and **[Where Should a Dissolved Company's Books Be Kept?](/en/blog/hk-companies-ordinance-s758-dissolved-company-books)**.

---
*Cross-posted from [Long Drive Blog](https://longdrive.cc/blog) — permanent storage on Arweave. 本文由超算国际（香港）自动发布。*
