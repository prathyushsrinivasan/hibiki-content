# Hibiki optional content

Twelve optional Japanese and Mandarin vocabulary packs for Hibiki: Beginner 1/2,
Intermediate 1/2, and Advanced 1/2 in each language. Each pack contains 20 entries,
20 isolated human word recordings, and 20 complete human sentence recordings.
Longer intermediate/advanced examples are preserved, up to about 18 seconds.

This repository contains content only. Hibiki application source is maintained
separately and is not published here.

## Use

In Hibiki, open Words → Optional vocabulary packs and download a level. It becomes
available in Word sets and works offline once installed. Alternatively download
the corresponding `.hibikipack` file from the `packs-v1.0.1` release and choose
Install from file. Version 1.0.1 archives require Hibiki 1.1.0 or later.
The app checks actual AAC decoding support and selects a PCM WAV edition when
needed. For manual transfer to a browser without AAC, choose `-wav.hibikipack`.

Downloads are pinned to the `packs-v1.0.1` Git tag. Published files are immutable;
future versions use a new tag and matching app catalogue. `catalogue.json` gives
actual archive sizes, SHA-256 hashes, file indexes, and playback metadata. The
twelve language/level JSON files retain full individual recording, dictionary,
text, and translation provenance. They are the source export revision, which is
versioned separately from the installable archive format.
The earlier `packs-v1` preview remains available for existing installations;
current apps offer the explicit 1.0.1 update while preserving saved reviews.

## Review status

All 480 recordings have been prepared and checked for decoding, duration, signal,
and matching hashes. Text review corrected five Japanese examples that previously
matched the wrong sense or reading. Fourteen additional examples were replaced
to preserve unique sentence ownership across all 439 distinct installed words.
These are **preview packs**: native editorial
and listening review is still pending. The levels are teaching groupings, not
certified JLPT or HSK levels. Reading aids may need contextual corrections.

## Attribution and terms

There is no single licence covering every recording. Read `NOTICE.md` and each
entry's separate source/author/licence fields. Some Tatoeba audio is CC BY-NC 4.0
and must remain noncommercial. Dictionary derivatives retain CC BY-SA 4.0 terms.
Public access does not remove individual licence conditions.

Audio is human recorded; no generated speech is used. Prepared files are mono
24 kHz AAC-LC at 48 kbps, with optional mono 16 kHz PCM WAV compatibility editions.
Complete isolated words and complete sentence regions
are used; words are not cut from sentence recordings. Original masters remain
with their named providers; source hashes and excerpt boundaries are retained.
