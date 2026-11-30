---
# PHIL: the body below is a DRAFT by Claude, from the libaraxia README, ROADMAP
# and CLAUDE.md. Rewrite it in your own words (it's also in _rewrite/).
# Screenshots: the Shelf style (dark), Phil's books seen from the dev server's
# `claude` account (/books/user/Phil), taken 2026-11-30 by hand, so
# scripts/screenshot.mjs skips this entry.
title: Libaraxia
url: https://github.com/philcifone/libaraxia
url_label: Source on GitHub
screenshot_manual: true
screenshot_alt: "Libaraxia's Shelf style: a wooden card-catalog drawer for Books, Movies & TV and Music above bookcases of book covers"
client_type: Personal library catalog
year: 2024–present
stack: [Python, Flask, SQLite, Tailwind CSS]
featured: true
category: project
summary: A self-hosted catalog for the books, movies and music I own, the ones I've read, watched or heard, and the ones I want. Scan a barcode to add an item, rate and review it, lend it out, and share one library with the people you live with.
screenshot: ./libaraxia.webp
screenshot_mobile: ./libaraxia-mobile.webp
order: 11
---

It runs on my own server, away from the prying eyes of corporations and AI. Everyone in the
house shares one catalog, friends can browse each other's shelves, and a Goodreads export
comes in with its ratings and reviews intact.

## Project Overview

Libaraxia started in December 2024 as a hobby project: a list of the books on my shelves, kept
on a machine I own. It kept growing. Movies and music joined the books, then reading history,
reviews, a wishlist, friends, and a library shared by everyone in the house. It now runs my own
collection every day.

## The Goal

A catalog that treats a personal collection the way an archive treats its holdings. Every item
has its record, its formats and its history. When something leaves the shelf, it's
deaccessioned, not deleted, so its reviews and reading sessions stay. Re-reads are tracked as
their own sessions. The data lives in one SQLite file that I can back up like anything else.

## The Build

Flask and SQLite, with plain JavaScript and Tailwind. Add an item by searching, typing an ISBN,
or scanning its barcode with a phone camera; the details and cover come from Google Books, Open
Library, TMDb, Discogs and MusicBrainz. It connects to my Audiobookshelf server for listening
progress, keeps track of what I've lent and to whom, and installs on a phone's home screen like
an app.

It has five styles, each in light and dark. Shelf is my favorite: covers stand on wooden
bookcases as boxes you can turn in 3D, with VHS tapes on the movie shelf.

## The Future

Next is the portfolio pass: an up-to-date README, fresh screenshots in every style, and a
showcase site with a demo. After that, scrobbling listens of my records.
