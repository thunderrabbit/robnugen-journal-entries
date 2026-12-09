---
title: "Phackin Phishermen"
tags: [ "2026", "" ]
author: Rob Nugen
date: 2026-12-09T21:09:00+09:00
draft: false
---

I just vibe coded a SKILL and script to use when I get phishing mails.
I already gave Claude readonly access to my email so when I get a message I can loosely describe it.
Claude finds it and scans the headers for the infra providers who would want to be notified of their servers being used for spam.

Claude drafts an email reporting it, gets my approval and then deterministically sends it with a script and an application password locked to `SMTP` (no read access).

