---
# The screenshots are the glitchRx README's own app captures
# (docs/images/app-desktop.webp, app-phone.webp), so scripts/screenshot.mjs skips it.
title: glitchRx
url: https://glitchrx.app
source: https://github.com/philcifone/glitchrx
screenshot_manual: true
screenshot_alt: "glitchRx on a computer: rooftops glitched into hot pink, purple and teal, beside its effect stack"
client_type: Data-bending & glitch art photo editor
year: "2026"
stack: [Rust, Svelte, Axum, Tauri]
featured: true
category: project
summary: A self-hosted glitch art editor inspired by data-bending photography in Audacity. It features live rendering, a handful of classic image adjustments, and masking capabilities in addition to its large set of Audacity-inspired audio effects and pixel sorting tools. It's made to be an all-in-one visual glitch editor. Any interested beta testers should email beta@glitchrx.app.
screenshot: ./glitchrx.webp
screenshot_mobile: ./glitchrx-mobile.webp
order: 10
---

It's made to be self-hosted, with its desktop app installer built in and macOS planned. Inside
you'll find it works in the command line, in the browser on your LAN, and in a desktop app.
Developed with mobile in mind, accessing the token-authenticated server web GUI on your LAN or
through a local VPN from anywhere is a breeze.

## Project Overview

I approached Claude with the idea of creating a visual renderer for glitch art that I was using
Audacity to make previously. There's something alluring to me about destroying and corrupting
digital data with the intention of making something beautiful. The irony isn't lost on me: I have
spent countless hours fretting over the maintenance of critical archival systems, doing everything
in my power to prevent almost exactly what I've created an application to do intentionally.

## The Goal

The goal was to build something exactly like what Audacity outputs when one imports an image as
raw data, adds an effect designed to alter a digital audio file, exports the raw data, then simply
re-adds the original file extension to the back of the image file, and voilà. Much like developing
a print in the darkroom, there appears your file with its blindly added glitch effect. The blind
process was arduous, but the effects that worked were compelling. I was always able to grab a few
good examples, but working in the dark like that was unsustainable for me, so the long-term effort
of developing a concentration and body of work with this technique never lasted. I parked it in
the back of my head as a wish-list item; a "wouldn't it be nice if…" type of fleeting thought.

## The Build

After slowly growing my own web design skills in order to expand on my self-hosting skills and
rely less on web builders for myself and for clients, it's becoming hard to deny the usefulness and
speed at which Claude can prototype and deploy an idea. Reservations aside, I knew I had little of
the developer experience I needed to develop an application like the glitch visualizer I had in
mind, but my DevOps, Linux sysadmin and UI/UX experience let me guide Claude more easily than I
could have without it. I found that the most important experience I have is the experience I've
had all along: being a photographer with an idea, and a problem to solve.

Originally developed to be a personal tool, it's quickly become the coolest thing I've ever had
Claude develop, and I wish for others to use and benefit from it. It runs on Rust, and has a
built-in CLI tool with a server so it can run in a browser on your network. There's a desktop app
for Linux, with macOS planned. I run it at home in a container, with the photographs I wish to
edit bind-mounted read-only, and a target directory bind-mounted as well to save images to. It's
isolated to your home directory; it'll never read outside of it. The server uses token-based
authentication when broadcast on the LAN, but it doesn't make any outbound network connections.

## The Future

I moved to Linux to embrace open source, and found photography on the other side of the wall to
be a little left behind. Blender, DaVinci, and even Audacity stand towering over the likes of GIMP
and Darktable when it comes to the wide adoption of free/open-source software as an industry standard,
and their lack of polish, UI intuitiveness, and the overall clunkiness of use shows. Adobe has
maintained its stranglehold on the rest of the consumer market. Yet nothing out there seems to
solve my problem. This does. It's connected directly to my filesystem and disks at home, no cloud
intermediary or account needed. I can be on my phone wherever, pull the files directly into a GUI
editor, and export to the same filesystem or directly onto my phone. It's invigorated my
photography workflow in ways I've been unable to since switching to Linux. I'm hoping some of the
simple ideas I've used here, which I find more beneficial than any modern attempt at a more
convenient workflow, take off. If no one else will, I'll have Claude program it myself and make it
open source.
