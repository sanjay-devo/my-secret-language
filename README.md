# My Secret Language

A mobile-first, Google-authenticated shared word dictionary.

## Features

- 3,000 fixed English-to-Hindi word mappings.
- Read-only two-column dictionary table.
- Google sign-in with Firebase Authentication.
- Shared dictionary stored in Firebase Realtime Database.
- One-time initial seeding; existing mappings are not overwritten by the app.
- Three-dot menu with sign-out only.
- Responsive white, black and grey interface.

## Setup

1. Enable **Google** under Firebase Authentication → Sign-in method.
2. Add `sanjay-devo.github.io` under Authentication → Settings → Authorized domains.
3. Publish the rules from `database.rules.json` in Realtime Database → Rules.
4. Enable GitHub Pages from the `main` branch, root folder.

On the first authenticated visit, the app seeds the word list and fixed mappings into Realtime Database if those nodes are empty. Do not leave database rules open to public writes.

## Data attribution

The Hindi vocabulary is adapted from **Shabd-Nidhi**, an open-source Hindi vocabulary dataset derived from NCERT Hindi textbooks (Classes 1–12), by NDH-GH: https://github.com/NDH-GH/shabd-nidhi

The source dataset is provided under **CC BY-SA 4.0**. This project retains attribution and shares the adapted vocabulary mapping under the same licence.

The English headwords are from the user-provided `top-3000.csv` list.

## Important

This is a fixed word-substitution dictionary, not modern cryptographic encryption. Anyone who obtains the complete dictionary can decode messages.
