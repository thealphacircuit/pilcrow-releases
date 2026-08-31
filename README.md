<!--
  Source for the README of github.com/thealphacircuit/pilcrow-releases.

  Kept here so it is version-controlled alongside the app it describes, and
  copied over when it changes. Deliberately short: everything about features,
  privacy and use cases lives on the website, and two copies of that prose
  would drift until one of them was wrong. This file carries only what a
  GitHub visitor needs and the site does not own.
-->

# Pilcrow

Local dictation for macOS. Tap a key, speak, and the text lands in whatever
field has focus. Transcription runs on-device.

**[Download the latest release](https://github.com/thealphacircuit/pilcrow-releases/releases/latest)**
· [pilcrow.thealphacircuit.com](https://pilcrow.thealphacircuit.com)

## Requirements

- macOS 26 or later
- Apple silicon or Intel (universal binary)

## Installing

Open the DMG and drag Pilcrow to Applications. The app is signed with a
Developer ID certificate and notarised by Apple, so it opens without a
Gatekeeper warning.

Pilcrow lives in the menu bar. There is no Dock icon and no window.

## Permissions it asks for, and why

- **Microphone** — to hear you. Audio is transcribed on-device and never
  uploaded.
- **Speech Recognition** — macOS 26's on-device recogniser. Nothing is sent to
  a server.
- **Accessibility** — to paste the finished text into the app you were already
  typing in, without stealing focus. macOS classes synthetic keystrokes as an
  accessibility capability, which is why a dictation app asks for it.

Without Accessibility, dictation still works and the transcript goes to your
clipboard instead of being lost.

## About this repository

This repository hosts releases and issues. The source is not public.

Bug reports and feature requests are welcome in
[Issues](https://github.com/thealphacircuit/pilcrow-releases/issues), or by email to
support@thealphacircuit.com.
