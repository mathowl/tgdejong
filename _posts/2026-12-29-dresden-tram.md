---
layout: post
title: A small app for getting around Dresden
date: 2026-12-29 10:00:00 +0100
description: Live tram departures from your favourite stops in Dresden
tags: android AI dresden
categories: software
related_posts: false
permalink: /blog/2026/dresden-tram/
---

Since arriving in Dresden for my research stay at the Max Planck Institute, I have been using the tram almost every day. Most of the time, I simply want to know when the next tram leaves from one of the few stops I regularly use.

Rather than repeatedly looking up the same stops, I decided to build a small Android application with the help of AI: **Dresden Tram**.

The idea is deliberately simple:

- Search for a tram stop in Dresden and save it as a favourite.
- View upcoming departures, including the tram line and destination.
- Distinguish real-time departure estimates from scheduled times.
- Automatically refresh the departure board every 30 seconds.

The app retrieves its information from the VVO transport data service and does not require an account or access to the user's location.

What I find particularly interesting is how AI-assisted development makes it possible to turn a small everyday inconvenience into a functioning piece of software. Not every application needs to be a large project or commercially viable. Sometimes it is enough to build something that makes one's own life a little easier.

**Download:** [Dresden Tram 1.0 (Android APK)]({{ '/assets/apk/Dresden_Tram_1.0.apk' | relative_url }})
